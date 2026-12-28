+++
date = '2026-12-25T17:30:26+08:00'
title = '资源的加载'
summary = '资源加载的策略'
categories = ['软件工程']
tags = ['前端', '资源', '编程', '工程']
+++

## 思想
* 演进式的软件架构
  
  只保留用到的资源，多余的应少尽少。随着项目的发展，后续根据需要调整资源。

* 减少人类的心智负担
  
  只需关注用到的资源

## 策略

* 明确的按需加载优先考虑[（手动导入）][manual]，示例：
  ```vue
  <template>
    <el-button>使用 ElButton 组件</el-button>
  </template>

  <script setup lang="ts">
    // 明确的命名式导入 ElButton 组件
    import { ElButton } from 'element-plus'
  </script>
  ```

* 若能在团队中达成共识可采用隐含的按需加载[（自动按需导入）][automatic]，示例：
  ```vue
  <template>
    <el-button>通过自动导入的配置，使用 ElButton 组件</el-button>
  </template>

  <script setup lang="ts">
    // 此处不再明确导入 ElButton 组件
  </script>
  ```

## 目的
* 利于网路传输
* 利于人类理解和溯源


[manual]: https://element-plus.org/zh-CN/guide/quickstart#%E6%89%8B%E5%8A%A8%E5%AF%BC%E5%85%A5  "手动导入"
[automatic]: https://element-plus.org/zh-CN/guide/quickstart#%E8%87%AA%E5%8A%A8%E5%AF%BC%E5%85%A5-%E6%8E%A8%E8%8D%90  "自动导入"
