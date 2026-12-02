---
title: 定义MCP Server
published: 2026-11-29
updated: 2026-11-29
description: 如何使用mcp，怎么自己创建mcp
image: ''
tags: [MCP]
category: MCP
draft: false 
---
# 一、在vs中接入mcp
我们需要在vs中下载一个叫`cline`的插件，然后登录我们的账号，在下面的页面中添加mcp：
![pos](mcpUse1.png)
添加远程是为了Streamable Http准备的，编辑配置就是stdio，这里我们需要自己配置JSON，成功后就会出现图中你自己添加的mcp名称，以及绿色的原点
# 二、使用spring ai开发mcp
其实本质还是开发tool，但是不是通过Function Call去调用，而是作为一个MCP去让别的智能体或者LLM去调用
## stdio本地调用
文件配置：
~~~yml
spring:
  main:
    web-application-type: none # 不启动内嵌Tomcat，关闭Web服务
    banner-mode: off # 关闭Spring启动logo，避免打印到stdout污染MCP报文

  ai:
    mcp:
      server:
        name: mcp-server
        version: 1.0.0
        stdio: true 
        enabled: true # 开启MCP Server
        type: SYNC # 同步模式（还有 ASYNC 异步响应式）

~~~
我们先定义tool：
~~~java
@Service
public class WeatherService {

    @Tool(name = "getWeather", description = "根据城市名称查询天气信息")
    public String getWeather(String city) {
        if (city == null) {
            return "请提供城市名称";
        }
        return switch (city) {
            case "北京" -> "北京: 晴, 25°C";
            case "上海" -> "上海: 多云, 22°C";
            case "深圳" -> "深圳: 小雨, 28°C";
            default -> city + ": 下雪, -20°C";
        };
    }
}
~~~
然后注册到`ToolCallbackProvider`中：
~~~java
  @Bean
    public ToolCallbackProvider weatherTools(WeatherService weatherService) {
        // 自动扫描 WeatherService 中带有 @Tool 注解的方法
        return MethodToolCallbackProvider.builder().toolObjects(weatherService).build();
    }
~~~
之后我们不需要启动，因为我们这是java编写的，所以我们需要以java的形式启动，那么就需要打包成jar包，之后配置JSON，这里我们仍旧在vs中调用，也可以在codex，cursor等中调用
~~~JSON
{
  "mcpServers": {
    "weather-stdio": {
      "disabled": false,
      "timeout": 60,
      "type": "stdio",
      "command": "java",
      "args": [
        "-jar",
        "D:\\LLMentor\\LLMentor\\mcp\\mcp-server-stdio\\target\\mcp-server-stdio-1.0.0-SNAPSHOT.jar"
      ]
    }
  }
}
~~~
最后调用：
![res](mcpUse2.png)
## Streamable HTTP调用
注意的是这里需要启动项目，提供端口，才能被调用，与stdio的本地子线程不一样；<br>
文件配置：
~~~yml
spring:
  application:
    name: mcp-weather-streamable
  ai:
    mcp:
      server:
        ## 这个地方改成STATELESS，就是无状态模式
        protocol: STREAMABLE
        name: streamable-mcp-server
        version: 1.0.0
        type: SYNC
        instructions: "这个服务是用来查询城市天气的。"
        resource-change-notification: true
        tool-change-notification: true
        prompt-change-notification: true
        streamable-http:
          mcp-endpoint: /api/mcp #相比较与sse，只有一个端点了
          keep-alive-interval: 30s

~~~

这里我们通过路径访问的话，需要先初始化也就是mcp工作第一阶段，之后成功后在进行后续的mcp调用<br>

这个地方需要注意的是，请求头必须按照如下方式设置才能访问。
MCP 的 Streamable HTTP 协议规定，服务端可能会根据情况返回 SSE 流（Server-Sent Events）或者普通的 JSON 响应。因此，规范要求客户端必须在 Header 里声明它能同时处理这两种格式。 
![this](mcpUse3.png)
Server 校验版本、能力，在响应头里吐出：`Mcp-Session-Id: uuid-xxxx`**之后所有后续请求（initialized、tools/list、call_tool、订阅），请求头必须带上这个 Header**<br>

**但是新版规范：移除了 Mcp-Session-Id、去掉 initialize 握手，变成无会话（sessionless）**
- 不再需要粘会话，请求可以随便负载均衡到任意实例
- 能力、版本信息放在每个请求的`_meta`里携带
- 现在很多 SDK 正在迁移，新旧不互通