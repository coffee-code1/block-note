---
title: RAG文档分片
published: 2026-12-03
updated: 2026-12-03
description: 在spring AI中如何实现RAG的文档分片
image: ''
tags: [RAG,chunk]
category: RAG
draft: false
---
# 文档分片有啥用
由于上下文限制，我们如果遇到文档较长的情况，无法一下子全部输给大模型，这个时候就需要进行文档分片
# 分片方式
比较典型的都是分成以下5个：
- Fixed Size Chunking（固定大小分块）
- Recursive Chunking（递归分块）
- Document Based chunking（基于文档分块）
- Semantic Chunking（语义分块）
- LLM-based Chunking（基于LLM分块）
其中递归分块,文档以及语义分块最为常用
## 固定大小分片
最原始的方式，指定字数进行分块，我们可以设置`chunk_size`：块中的字符数量,`chunk_overlap`: 顺序块中重叠的字符数两个参数。
## 递归分片
这里是spring AI Alibaba提供的，
根据一些我们指定的符号进行分片,之所以叫递归是因为在源码中：
~~~java
public class RecursiveCharacterTextSplitter extends TextSplitter {
    private final int chunkSize;
    private final String[] separators;

    public RecursiveCharacterTextSplitter() {
        this(1024);
    }

    public RecursiveCharacterTextSplitter(int chunkSize) {
        this(chunkSize, (String[])null);
    }

    public RecursiveCharacterTextSplitter(int chunkSize, String[] separators) {
        if (chunkSize <= 0) {
            throw new IllegalArgumentException("Chunk size must be positive");
        } else {
            this.chunkSize = chunkSize;
            this.separators = (String[])Objects.requireNonNullElse(separators, new String[]{"\n\n", "\n", "。", "！", "？", "；", "，", " "});
        }
    }

    public List<String> splitText(String text) {
        List<String> chunks = new ArrayList();
        this.splitText(text, 0, chunks);
        return chunks;
    }

    private void splitText(String text, int separatorIndex, List<String> chunks) {
        if (!text.isEmpty()) {
            if (text.length() <= this.chunkSize) {
                chunks.add(text);
            } else if (separatorIndex >= this.separators.length) {
                for(int i = 0; i < text.length(); i += this.chunkSize) {
                    int end = Math.min(i + this.chunkSize, text.length());
                    chunks.add(text.substring(i, end));
                }

            } else {
                String separator = this.separators[separatorIndex];
                String[] splits;
                if (separator.isEmpty()) {
                    splits = new String[text.length()];

                    for(int i = 0; i < text.length(); ++i) {
                        splits[i] = String.valueOf(text.charAt(i));
                    }
                } else {
                    splits = text.split(separator);
                }

                for(String split : splits) {
                    if (split.length() > this.chunkSize) {
                        this.splitText(split, separatorIndex + 1, chunks);
                    } else {
                        chunks.add(split);
                    }
                }

            }
        }
    }
}

~~~
这里是会递归调用此方法`splitText`的:
~~~java
  for(String split : splits) {
                    if (split.length() > this.chunkSize) {
                        this.splitText(split, separatorIndex + 1, chunks);
                    } else {
                        chunks.add(split);
                    }
                }

~~~
## 文档分片
在 Spring AI 的 ETL Pipeline 模块中，**TextSplitter** 是所有文本拆分器的抽象基类。它定义了统一的接口，任何拆分策略（按句、按段、按 token）都可以通过继承它实现。<br>

但是目前，Spring AI 官方仅提供了一个具体实现类：**TokenTextSplitter**：按 **token** 数量 **拆分文本**。Token 是模型处理文本的最小单位，可能由一个或多个字符组成。<br>

`TokenTextSplitter`
~~~java
/**
 * 文档分片
 */
public List<Document> split(List<Document> documents) {
    if (CollectionUtils.isEmpty(documents)) {
        return Collections.emptyList();
    }

    TokenTextSplitter splitter = new TokenTextSplitter(
            // 每块最多 600 tokens
            600,
            // 每块至少 400 字符再考虑断点
            300,
            // 太短的不做嵌入
            5,
            // 最多拆分8000块
            8000,
            // 保留句号、换行符
            true
    );

    return splitter.apply(documents);
}
~~~
>[!TIP]
这五个参数分别是：
- chunkSize：每个文本块的目标大小（以token为单位）（默认值：800）。切分后的每个 Document 对象包含的最大 Token 数量。
- minChunkSizeChars：每个文本块的最小字符数（以字符为单位）（默认值：350）。如果拆分出的最后一块字符数少于这个值，它可能会被丢弃或合并，以防止生成过短、没有语义信息的碎片。
- minChunkLengthToEmbed：只有长度超过此值的块才会被发送给向量模型。这可以过滤掉无意义的空行或超短片段。
- maxNumChunks： 单个文档允许拆分出的最大块数（默认值：10000）。防止因为文档过大导致生成太多分块。
- keepSeparator：是否在块中保留分隔符（如换行符）（默认值：true）。

# 父子分片
## 什么是父子分片
父子分片通过将大块文本作为父块保留上下文，将其切分为多个子块用于检索，从而兼顾两者优势。<br>
- 小分片（如句子或短段落）语义粒度细，便于精确匹配用户查询，但往往缺乏足够的上下文，导致生成时信息不完整。
- 大分片（如整段或整节）包含丰富上下文，有利于生成高质量回答，但可能因内容冗余而降低检索相关性（“信号稀释”问题）。

检索阶段使用子块（较小、语义聚焦）进行向量匹配，提高与用户查询的语义对齐度。生成阶段则返回对应的父块（较大、上下文完整）作为 LLM 的输入，确保模型拥有足够背景信息生成准确、连贯的回答。从而避免因单纯使用大块导致的“高召回但低精度”，或单纯使用小块导致的“高精度但低召回/低生成质量”。

## 有什么优点
父子分片主要解决的是文本分片同一内容被切分到不同的片段，虽然我们之前设置了overlap重叠，但是如果是对于图片链接这样的文本就会出现问题了<br>
## 工作原理
我们将子分片存入向量库，父分片因为又可能太长而只存入关系型数据库中，所以我们只对子分片向量化，然后进行检索查询，召回之后，我们判断下这个分片是不是子分片，如果是的话，则取出他的父分片的id，去关系型数据库查询出完整的父分片，替换子分片内容，交给LLM做资料参考。
>[!TIP]
但是这样的分片方式spring AI，spring AI Alibaba，Langchain4j目前都没有提供封装好的API