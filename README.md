# student-coursework-code-skill

面向**电子信息类专业大学生**的 WorkBuddy / Claude 风格 Skill：在老师发来的单片机/嵌入式课程工程（如 STM32 Keil 的 `STU(完善程序)` 模板）上，做**学生课堂水平的最小补全**——只填空函数/待完善处，不删除、不重写老师原有代码，交付“像学生自己写的、课堂能讲通”的代码。

> A WorkBuddy / agent skill for Electronic Information majors: completes university microcontroller/embedded coursework templates in a student-level, fill-in-the-blanks style, without deleting, rewriting, or over-engineering the teacher's starter code.

## 适用场景

- 专业：电子信息工程、通信工程、自动化、测控技术与仪器、电气类
- 课程：单片机原理与应用、嵌入式系统、微机原理、电子技术课程设计、传感器与检测、通信实验
- 平台：STM32F103 等 Cortex-M（Keil MDK + STM32F10x 标准外设库）、51 单片机（Keil C51）
- 题型：GPIO 点灯/流水灯、外部中断按键、定时器溢出中断、PWM、USART 串口、ADC、输入捕获、I2C/SPI、DMA 等
- 触发词：`完善工程`、`补全程序`、`补全代码`、`学生水平`、`课程作业/课堂作业`、`STU 完善程序`、`单片机/嵌入式实验`，或显式 `@student-coursework-code`

## 核心规则（Skill 里写死了）

1. **只补全，不重写**：只填模板里空着的函数，或在同类函数旁按原风格追加（如已有 `TIM6_Config` 再加 `TIM7_Config`），必要时头文件只加最小声明；老师原有的代码、注释、函数名、宏、结构一律不动。先备份，改完核对“只增不删”。
2. **学生课堂水平**：只用课堂教过的标准库写法（RCC / GPIO / TIM / NVIC / USART 等），参数直接写字面值并配一句简短中文注释说明计算；**不要**宏推导、`#if` 编译期断言、辅助函数、返回值改造（`void→u8`）、时钟读回、失败回滚、异常处理、性能优化这类工程化写法。
3. **保持文件原貌**：沿用原文件 tab 缩进、模板块注释、CRLF 换行；Keil 源码保持 GBK(ANSI) 编码，避免中文乱码。
4. **回复简洁**：说明改了哪些文件/函数、参数怎么算、Keil 编译结果、备份位置；不必贴完整代码，用户要求时再贴。
5. **实际验证**：Keil 命令行编译到 `0 Error(s), 0 Warning(s)`；报错按本工程库头文件真实宏名修正。

Skill 内还包含电子信息课程常用计算与判据（72MHz 时钟树、定时器溢出公式、PWM 频率/占空比、NVIC 分组、串口波特率、本板常见引脚）和 Keil 旧缓冲区不刷新等常见坑。

## 安装

把整个目录放到你的 skills 目录即可：

```bash
# 项目级（只对当前工作区生效）
<工作区>/.workbuddy/skills/student-coursework-code/

# 用户级（所有项目生效）
~/.workbuddy/skills/student-coursework-code/
```

Windows 用户级路径：`C:\Users\<用户名>\.workbuddy\skills\student-coursework-code\`。

目录结构：

```
student-coursework-code/
├── SKILL.md                      # 技能主体（规则、流程、正反例、常见坑）
└── references/
    └── prompt-template.md        # 可直接复制到任意 AI 对话的独立提示词
```

## 使用

- 在对话里直接 `@student-coursework-code`，例如：
  `@student-coursework-code 完善工程 PWM_Output，题目：TIM2 四路 PWM + 通道1中断翻转 PB0 驱动蜂鸣器`
- 或者自然语言触发：“按学生课程作业水平完善工程，不要动老师原代码，只在原代码上补全”
- 不支持 skill 的模型：直接复制 `references/prompt-template.md` 里的提示词，填入工程路径和题目要求即可。

## 备注

- 兼容 WorkBuddy 的 skill 格式；`SKILL.md` 的 frontmatter 带 `name` / `description`，带 `agent_created: true` 标记（表示由 AI 创建，可按需删掉）。
- 建议配合原理图/接线注释使用：引脚与有效电平（如本板 LED1=PC5 低电平亮、蜂鸣器 PB0 高电平响）以实际工程为准。
