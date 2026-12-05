---
title: "STM32 入门：点亮第一个 LED（GPIO）"
date: 2026-12-05
tags: ["STM32", "GPIO"]
categories: ["STM32"]
draft: false
cover:
  image: "/img/led-cover.jpg"
  alt: "STM32 点亮 LED"
---

嵌入式入门第一课，几乎都是点亮一个 LED。这篇记录 STM32F103 上 GPIO 点灯的最小流程。

## 原理

STM32 的每个 GPIO 引脚可以配置成输入或输出。点灯只需要三步：

1. 使能对应 GPIO 端口的时钟（挂在 APB2 总线上）
2. 配置引脚为**推挽输出**，并设置速度
3. 输出高 / 低电平控制 LED

以 PC13（很多核心板自带的板载 LED）为例。

## 关键代码（标准外设库）

```c
// 1. 使能 GPIOC 时钟
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOC, ENABLE);

// 2. 配置 PC13 为推挽输出
GPIO_InitTypeDef GPIO_InitStructure;
GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_13;
GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_Out_PP;  // 推挽输出
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
GPIO_Init(GPIOC, &GPIO_InitStructure);

// 3. 点亮 / 熄灭
GPIO_ResetBits(GPIOC, GPIO_Pin_13);  // 低电平点亮（视电路而定）
GPIO_SetBits(GPIOC, GPIO_Pin_13);    // 高电平熄灭
```

## 踩坑记录

- **忘了开时钟**：引脚没反应，这是新手最常见的坑
- **高低电平方向**：LED 是低电平点亮还是高电平点亮要看电路。PC13 板载 LED 一般是低电平点亮（阳极接 3.3V）
