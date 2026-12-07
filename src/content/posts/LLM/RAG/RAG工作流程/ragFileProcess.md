---
title: RAG文档预处理
published: 2026-12-03
updated: 2026-12-03
description: 在spring AI中如何实现RAG的文档预处理
image: ''
tags: [RAG,文档预处理]
category: RAG
draft: false 
---
# 一、文档预处理有啥用
文档预处理就是始文档进行加载、解析，并转换为能够统一处理的标准化格式。<br>
在这一步文档的格式都是不同的个比如`md`,`pdf`,`docx`等等格式，我们就需要根据不同的格式的处理方式，处理文档，消除一些无用的符号，处理成统一的格式（document类）<br>


- 文档预处理的目标，是让后续的“分片”和“向量化”能够在干净的数据上进行，从源头上保证知识库索引的质量。

- 文档预处理是构建高质量知识库的基础，它主要包含两个关键步骤：**文档读取和数据清洗**。

# 二、文档读取（1.1.0版本）
在springAI中提供了核心类`DocumentReader`：
~~~java
public interface DocumentReader extends Supplier<List<Document>> {
    default List<Document> read() {
        return (List)this.get();
    }
}
~~~
>[!TIP]
其中`Document`类就是规定的最后统一的格式，这里的核心类与2.1版本是一致的

然后针对不同的文档格式，定义了对应的reader类去实现这个类，在1.1.0版本中：
![class](FileProcess1.png)

2.1新版中：
![class](FileProcess2.png)
我们发现在新版本中没有任何变化
## 2.1 `JsonReader`使用
这里为了方便调用，我们采取策略模式，定义一个接口：
~~~java
public interface DocumentReaderStrategy {
    /**
     * 判断是否支持该文件
     */
    boolean supports(File file);

    /**
     * 读取文件并返回 Document 列表
     */
    List<Document> read(File file) throws Exception;
}
~~~
然后让不同的文档格式去实现此类最后有策略工厂对外统一被调用：
~~~java
@Component
public class DocumentReaderFactory {

    @Autowired
    private List<DocumentReaderStrategy> strategies;

    public List<Document> read(File file) throws IOException {
        for (DocumentReaderStrategy strategy : strategies) {
            if (strategy.supports(file)) {
                return strategy.read(file);
            }
        }
        throw new IllegalArgumentException("不支持的文件类型: " + file.getName());
    }
}

~~~
`JsonReader`的使用：

~~~java
@Service
public class JsonReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {

        String name = file.getName().toLowerCase();
        return name.endsWith(".json");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        Resource resource = new FileSystemResource(file);
        JsonReader jsonReader = new JsonReader(resource);
        return jsonReader.get();
    }
}

~~~
>[!TIP]
把**本地磁盘文件**包装成 Spring 的 `Resource` 统一资源抽象。
Spring 的 `Resource` 接口统一了不同来源文件的读取方式（类路径、本地文件、网络资源），很多组件（包括前面在用的 Spring AI 的各类 `DocumentReader`）接收 `Resource` 作为入参。

## 2.2 `JsoupDocumentReader`
~~~xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-jsoup-document-reader</artifactId>
 <version>1.1.0</version>

</dependency>
~~~
~~~java
@Service
public class JsoupReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {

        String name = file.getName().toLowerCase();
        return name.endsWith(".html") || name.endsWith(".htm");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        Resource resource = new FileSystemResource(file);
        // 读取配置
        JsoupDocumentReaderConfig config = JsoupDocumentReaderConfig.builder()
                // 只提取p标签段落
                .selector("ne-p")
                // 文件编码
                .charset("UTF-8")
                // 包含超链接
                .includeLinkUrls(true)
                // 提取meta标签的元数据
                .metadataTags(List.of("author", "date"))
                // 添加自定义元数据
                .additionalMetadata("filename", file.getName())
                .build();

        return new JsoupDocumentReader(resource, config).get();
    }
}
~~~
## 2.3 `MarkdownDocumentReader`
~~~xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-markdown-document-reader</artifactId>
  <version>1.1.0</version>

</dependency>
~~~
~~~java
@Service
public class MarkdownReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {

        String name = file.getName().toLowerCase();
        return name.endsWith(".md");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        // 读取配置
        MarkdownDocumentReaderConfig config = MarkdownDocumentReaderConfig.builder()
                // 水平线分割生成新文档
                .withHorizontalRuleCreateDocument(false)
                // 不包含代码块
                .withIncludeCodeBlock(false)
                // 不包含引用
                .withIncludeBlockquote(false)
                // 添加文件名元数据
                .withAdditionalMetadata("filename", file.getName())
                .build();
        Resource resource = new FileSystemResource(file);
        return new MarkdownDocumentReader(resource,config).get();
    }
}

~~~

## 2.4 `ParagraphPdfDocumentReader`
~~~xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-pdf-document-reader</artifactId>
  <version>1.1.0</version>

</dependency>
~~~
这个包里面提供了两个reader：**ParagraphPdfDocumentReader**、**PagePdfDocumentReader**<br>
他俩的区别是，`PagePdfDocumentReader` 是“按页切分”，而 `ParagraphPdfDocumentReader` 是“按语义段落切分”。
~~~java
@Service
public class PdfReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {

        String name = file.getName().toLowerCase();
        return name.endsWith(".pdf");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        Resource resource = new FileSystemResource(file);

        // 读取配置
        PdfDocumentReaderConfig config = PdfDocumentReaderConfig.builder()
                .withPageTopMargin(50)         // 忽略顶部50个单位的页眉
                .withPageBottomMargin(50)      // 忽略底部50个单位的页脚
                .withPagesPerDocument(1)       // 每一页作为一个 Document
                .withPageExtractedTextFormatter(new ExtractedTextFormatter.Builder()
                        .withNumberOfTopTextLinesToDelete(0) // 每页再额外删掉前0行
                        .build())
                .build();

        ParagraphPdfDocumentReader pdfReader = new ParagraphPdfDocumentReader(resource, config);
        return pdfReader.read();
    }
}

~~~

## 2.5 `TextReader`
~~~java
@Service
public class TextReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {
        String name = file.getName().toLowerCase();
        return name.endsWith(".txt") || name.endsWith(".tex") || name.endsWith(".text");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        Resource resource = new FileSystemResource(file);
        TextReader textReader = new TextReader(resource);
        return textReader.get();
    }
}

~~~
## 2.6 `TikaDocumentReader`
一种通用文件处理器，可以处理大部分常见文档格式，如word、pdf、ppt等等，可以自动识别文档类型并提取文本和元数据。  
~~~xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-tika-document-reader</artifactId>
  <version>1.1.0</version>

</dependency>
~~~
~~~java
@Service
public class TikaReaderStrategy implements DocumentReaderStrategy {
    @Override
    public boolean supports(File file) {

        String name = file.getName().toLowerCase();
        return name.endsWith(".doc") || name.endsWith(".docx");
    }

    @Override
    public List<Document> read(File file) throws IOException {
        Resource resource = new FileSystemResource(file);
        return new TikaDocumentReader(resource).get();
    }
}

~~~

有些reader是独立的，所以需要引入相关依赖，有些就是spring AI中内置的就不需要引入依赖了<br>

测试接口：
~~~java
@RestController
@RequestMapping("/rag")
public class RagReaderController {

    @Autowired
    private DocumentReaderFactory documentReaderFactory;

    @RequestMapping("/read")
    public String read(String filePath) {
        List<Document> documents;
        try {
            documents =documentReaderFactory.read(new File(filePath));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

        System.out.println(documents.size());
        StringBuffer sb = new StringBuffer();
        for (Document document : documents) {
            sb.append(document.getText());
            System.out.println(document.getText());
            System.out.println(document.getMetadata());
            System.out.println("========");
            sb.append("========================");
        }
        return sb.toString();
    }
}
~~~

# 三、数据清洗
就是取出一些字符的干扰，比如‘‘ ， 。 ？ / 等符号，以下的规则都是自己自定义的
~~~java
public class DocumentCleaner {
    public static List<Document> cleanDocuments(List<Document> documents) {
        if (CollectionUtils.isEmpty(documents)) {
            return documents;
        }

        return documents.stream().map(doc -> {
            if (doc == null || doc.getText() == null) {
                return doc;
            }

            String text = doc.getText();

            // 1. 去掉多余空白字符（空格、制表符、换行等）
            text = text.replaceAll("\\s+", " ").trim();

            // 2. 去掉无意义的乱码或特殊符号
            text = text.replaceAll("[^\\p{L}\\p{N}\\p{P}\\p{Z}\\n]", "");

            // 3. 可选：统一大小写
            // text = text.toLowerCase();

            // 4. 按换行拆分段落，去除重复段落
            String[] paragraphs = text.split("\\n+");
            Set<String> seen = new LinkedHashSet<>();
            for (String para : paragraphs) {
                String trimmed = para.trim();
                if (!trimmed.isEmpty()) {
                    seen.add(trimmed);
                }
            }

            text = String.join("\n", seen);

            return new Document(text);
        }).collect(Collectors.toList());
    }
}

~~~