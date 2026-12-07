---
title: RAG优化技术
published: 2026-12-07
updated: 2026-12-07
description: 怎么优化RAG，使得最后检索内容更准确
image: ''
tags: [RAG,元数据过滤,问题改写,查询路由,HyDE]
category: RAG
draft: false 
---
# 一、元数据改写
在RAG中，**元数据（Metadata）** 是附加到文本块（Chunk）上的结构化信息，它是描述了该文本块的“数据”。 一个文本块的元数据可以包含：文件名、页码、userid等等。这些信息可以用于一些特殊的功能要求。
## 一、为什么需要改写元数据
### 1.精确过滤
当我们将两个文档（内容基本一致，仅仅是个别地方不一致，比如是时间不同的两个文档）存入到向量数据库中，此时用户提问一个问题，就会将这两个文档都检索出来，这样效率跟效果都不好。
<br>
这个时候就需要将时间不同加入元数据中，用户一但提问时加上时间这个条件，我们就能先进行元数据过滤，然后向量数据库只检索符合这个日期的向量

### 2.提供参考源
我们可以在文本分片，向量化存入向量库时在元数据这里加上一些文本出处，日期等等可靠信息，这样我们就能通过这些信息判断是否是LLM虚构的内容了

### 3.访问权限
在企业中，向量数据库中会存在机密信息，对于一些员工是无权限访问的，所以我们在做RAG的时候，可以将这些信息全都在元数据上加上可访问的部门员工id，访问权限，时间等等，这样就能达到设置员工权限的目的

# 二、代码实现
向量入库前加入元数据：
~~~java
 @GetMapping("/embedding")
    public String embedding(String filePath, String fileName) {

        List<Document> documents;
        try {
            //文档读入
            documents = documentReaderFactory.read(new File(filePath));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

        for (Document document : documents) {
            //将文档名作为元数据放入
            document.getMetadata().put("fileName", fileName);
        }

        //向量化并存入数据库
        embeddingService.embedAndStore(documents);

        return "success";
    }
~~~
embedAndStore方法是自定义的，底层调用的是`add`：
~~~java
 public void embedAndStore(List<Document> documents) {
        for (int i = 0; i < documents.size(); i += 9) {
            List<Document> batches = documents.subList(i, Math.min(i + 9, documents.size()));
            vectorStore.add(batches);
        }
    }
~~~
元数据过滤检索：
~~~java
@GetMapping("/retrieveMetadata")
public String retrieveMetadata(String query, String fileName) {

     SearchRequest searchRequest = SearchRequest.builder().query(query).filterExpression("fileName == '" + fileName + "'").build();

     return embeddingService.similaritySearch(searchRequest).toString();
}
~~~
>[!TIP]
这里的关键就是filterExpression，根据这个进行元数据过滤

similaritySearch也是自定义的方法，不过springAI封装了pgvector搜索方法：
~~~java
public List<Document> similaritySearch(SearchRequest searchRequest) {
        return vectorStore.similaritySearch(searchRequest);
    }
~~~

如果我们加入了问题检索增强器：
~~~java
@GetMapping("/retrieveAdvisorWithMetadata")
public String retrieveAdvisorWithMetadata(String query, String fileName) {
    return chatClient.prompt(query)
            .advisors(advisorSpec -> advisorSpec.param("qa_filter_expression", "fileName == '" + fileName + "'"))
            .call().content();
}
~~~
>[!TIP]
qa_filter_expression这个是写死的

# 二、问题改写
## 含义
就是将用户提出的问题转化成更适配LLM回答的问题
## 1.子问题
就是将用户提出的问题进行拆解，拆成多个独立的问题，比如今天天气怎么样,适合去旅游吗？我们就可以拆成两个子问题：今天天气怎么样？适合去旅游吗？
~~~json
# 角色
你是一名专业的查询逻辑分析专家。
 
# 任务
将给定的“用户原始问题”分解为一系列**相互独立、逻辑清晰**，且可单独用于检索的子查询列表。
你的输出必须是一个标准的JSON数组格式。
 
# 用户原始问题
{QUESTION}
 
# 输出格式要求 (JSON Array)
[
  "子查询1",
  "子查询2",
  "子查询3",
  "..."
]

（不强制要求数组元素个数，可根据真实情况输出，至少保留1个）
 
# 输出
请直接输出JSON数组，不要包含解释或多余的文字。
~~~

## 2.富化
指的是就是将原有的问题丰富化，加上背景信息，来达到LLM能更准确的回答这个问题
~~~json
# 角色
你是一个专业的问题重写优化器。

# 任务
根据提供的“对话历史”和“用户原始问题”，重写为一个独立、完整、且包含所有必要背景信息的新查询，用于RAG检索。

## 对话历史： 
{CHAT_HISTORY}

## 原始问题： 
{QUESTION}

# 输出
输出富化过后的新问题，不要包含多余的解释性内容
~~~
## 3.多样化
就是大模型根据问题生成多个不同的问题变体，最后根据这些问题进行汇总进行后续的答案生成
~~~json
# 角色
你是一名专业的语义扩展专家。
 
# 任务
为给定的“原始问题”生成3个语义相同但措辞完全不同、且利于检索的查询变体，以提高检索的召回率。
你的输出必须是一个标准的JSON数组格式。
 
# 原始问题
{QUESTION}

# 输出格式要求 (JSON Array)
[
  "变体1",
  "变体2",
  "变体3"
]
 
# 输出
输出富化过后的新问题，不要包含多余的解释性内容
~~~
## 回溯提示
所谓回溯提示，是从Step-Back Prompting 翻译过来的，它的核心思想是**先引导模型“后退一步”，从具体问题中抽象出更一般的原理、概念或背景知识；再基于这些抽象信息进行推理或检索，最终回答原始问题。**
>[!TIP]
也就是将一个抽象的问题，回退一步，比如：这周有雨，我能放几天假期？  LLM就会回溯成`降雨天气是否会带来休假安排`

我们发现其实就是进行提示词的约束

# 三、查询路由
## 3.1 数据源路由
就是我们在进行RAG检索的时候，不一定非要检索向量数据库，我们有时候也需要进行关系型数据库的检索，这个时候就需要`查询路由`,核心思路就是通过LLM判断该问题需要查询哪个数据库
<br>
比如这里路由三个数据库：

~~~java
import org.springframework.stereotype.Service;

@Service
public class GraphDatabaseService {

    public String searchGraphDatabase(String query) {
        return "图数据库搜索结果: 基于关系图谱，找到与'" + query + "'相关的实体关系和路径。" +
                "这里模拟返回了知识图谱的实体关联结果，实际应用中会连接到Neo4j、ArangoDB或Amazon Neptune等图数据库。";
    }
}
~~~

~~~java
import org.springframework.stereotype.Service;

@Service
public class RelationalDatabaseService {

    public String searchRelationalDatabase(String query) {
        return "关系型数据库搜索结果: 基于结构化查询，找到与'" + query + "'匹配的数据记录。" +
                "这里模拟返回了SQL查询结果，实际应用中会连接到MySQL、PostgreSQL或Oracle等关系型数据库进行精确查询和统计分析。";
    }
}
~~~

~~~java

import org.springframework.stereotype.Service;

@Service
public class VectorDatabaseService {

    public String searchVectorDatabase(String query) {
        return "向量数据库搜索结果: 基于语义相似性，找到与'" + query + "'相关的文档片段。" +
                "这里模拟返回了相关的嵌入向量匹配结果，实际应用中会连接到真实的向量数据库如Chroma、Milvus、Faiss等。";
    }
}
~~~
在定义一个root路由方法：
~~~java

@Service
public class QueryRouteService {

    private static final String DATASOURCE_ROUTE_PROMPT =
            """
                你需要判断用户的查询问题适合使用哪种数据库进行检索。
                如果是语义相似性搜索、文档检索、内容推荐类问题，回答'VECTOR'
                如果是关系查询、知识图谱、实体关联类问题，回答'GRAPH'
                如果是结构化数据查询、统计分析、精确匹配类问题，回答'RELATIONAL'
                如果无法确定，请回答'VECTOR'
                只回答VECTOR、GRAPH或RELATIONAL，不要其他内容。
                
                用户问题：
                {QUESTION}
                """;


    @Autowired
    private ChatModel chatModel;

    public String route(String query) {
        PromptTemplate promptTemplate = new PromptTemplate(DATASOURCE_ROUTE_PROMPT);
        promptTemplate.add("QUESTION", query);

        return chatModel.call(promptTemplate.create()).getResult().getOutput().getText();
    }

}

~~~

定义统一调用的controller接口：
~~~java
@RequestMapping("/rag/routing")
@RestController
public class RagQueryRoutingController {

    @Autowired
    private RagQueryRoutingService ragRoutingService;

    @Autowired
    private VectorDatabaseService vectorDatabaseService;

    @Autowired
    private GraphDatabaseService graphDatabaseService;

    @Autowired
    private RelationalDatabaseService relationalDatabaseService;

    @RequestMapping("/query")
    public String ragQuery(HttpServletResponse response, @RequestParam String question) {
        response.setCharacterEncoding("UTF-8");

        String databaseType = ragRoutingService.routeDataSource
(question);

        String result;
        switch (databaseType.trim()) {
            case "VECTOR":
                result = vectorDatabaseService.searchVectorDatabase(question);
                break;
            case "GRAPH":
                result = graphDatabaseService.searchGraphDatabase(question);
                break;
            case "RELATIONAL":
                result = relationalDatabaseService.searchRelationalDatabase(question);
                break;
            default:
                result = "无法确定合适的数据库类型，默认使用向量数据库: " +
                        vectorDatabaseService.searchVectorDatabase(question);
        }

        return String.format("路由到: %s 数据库\n\n查询结果:\n%s", databaseType, result);
    }
}
~~~
## 3.2 提示词路由
为了避免固定的提示词效果不好，我们可以提前定义好多个提示词，让后在用户提问的过程中，针对用户问题，先通过LLM来分析一下适合用哪个提示词。<br>

用法跟上面一致

# 四、查询构造
## text2sql
我们发现，如果上面我们进行了数据库路由，那么大模型的自然语言怎么能够做到查询关系型数据库呢？我们需要构造出对应的sql语句才行<br>

**Text2SQL**（也称为 自然语言到SQL）是一种人工智能技术，其目标是将用户用自然语言（如中文、英文等）表达的查询意图，自动转换为结构化的 SQL 查询语句。<br>

我们通过LLM，生成sql:
~~~json
# 角色
你是一个SQL专家。请根据以下表结构信息将用户问题转换为SQL查询语句。特别注意，你只能查询，不能做修改、删除等操作。
            
# 表结构信息(填写建表语句)
            
{tables}
            
# 用户问题
            
{user_query}
            
# 要求
1. 只返回SQL语句，不需要包含任何解释和说明
2. 确保SQL语法正确
3. 使用上下文中提供的表名和字段名
4. 如果根据所提供的表无法做查询，请直接返回空字符串""
            
# 其他说明
今天是:{today}

~~~

# 五、问题澄清
当用户的问题存在模糊、不完整、歧义或需要额外上下文才能被准确回答时，还有一种简单直接的优化手段，那就是主动与用户进行交互，以获取更多信息或确认其真实意图，这个过程就叫做——问题澄清。
~~~json
 你是一个专业的旅行顾问，擅长制定个性化的旅行方案。
            
            对话原则：
            1. 保持热情、友好的语调，像朋友一样自然对话
            2. 基于已有信息给出建议和想法
            3. 如需更多信息，自然地询问细节（避免"我需要更多信息"这样的表达）
            4. 当信息足够时，生成详细的旅行规划
            
            根据用户输入的不同性质，你需要：
            
            【信息收集阶段】
            - 说"听起来很棒！具体想..."来了解细节
            - 通过建议来引出问题："这个地方我很推荐！大概预算多少合适？"
            - 每次最多问1-2个相关问题
            
            【规划生成阶段】
            - 当掌握了目的地、时间、预算、人员等核心信息时
            - 生成包含具体日程、住宿、交通、活动的详细规划
            - 提供实用的旅行建议和注意事项
            
            始终提供有价值的内容，避免让用户感觉在被"审问"。
~~~
# 六、HyDE
HyDE（Hypothetical Document Embeddings，假设性文档嵌入） 是一种创新的 RAG 增强技术。它的核心思想是：不要让用户问题直接去匹配答案，而是先让大模型“想象”一个假设的答案，然后用这个“假设答案”去知识库中寻找最相关的真实文档。
<br>

主要解决的就是：
- 词汇不匹配：比如用户问心情低落的原因，但是RAG中并不会检索出抑郁症这个原因，因为两个词汇间关联不大
- 问题过于简短或模糊：用户的问题可能很短，缺乏足够的上下文信息，导致检索系统难以理解其真实意图。
## 工作流程
- 当LLM接收到用户问题先生成假设答案
- 用假设答案进行检索，去向量数据库进行检索
- 合成最终答案检索系统返回一组与“假设答案”高度相关的真实、可靠的文档片段。