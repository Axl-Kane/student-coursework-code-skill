---
name: student-coursework-code
description: '面向电子信息类专业大学生（电子信息工程、通信工程、自动化、测控技术与仪器、电气类等）的单片机/嵌入式课程作业：在老师发来的原始工程（如 STM32/Keil 的 "STU(完善程序)"、单片机原理、嵌入式系统、微机原理、电子技术课程设计模板）原有代码上做学生水平的最小补全——只填空函数/待完善处，绝不删除、重写或重构老师原有代码，只写课堂教过的写法（标准外设库、直接字面值、简短中文注释，不引入工程化宏/断言/辅助函数/异常处理）。当用户说"完善工程""补全程序""补全代码""学生水平""课程作业/课堂作业""STU 完善程序""单片机/嵌入式实验"，或在 Keil/STM32/51 等电子信息类课程工程里要求完成实验题目时使用。'
agent_created: true
---

# 电子信息专业课程作业代码补全

## 目标

面向**电子信息类专业**学生（电子信息工程、通信工程、自动化、测控技术与仪器、电气类等）的硬件/嵌入式课程作业：把老师给的工程当成"作业纸"，在原有源码上只做**填空式 / 追加式**补全，交付**像学生自己写的、课堂水平能讲得通**的代码。

## 适用场景（电子信息类课程）

- **课程**：单片机原理与应用、嵌入式系统、微机原理、电子技术课程设计、传感器与检测、通信实验等。
- **平台**：STM32F103 等 Cortex-M（Keil MDK + STM32F10x 标准外设库）、51 单片机（Keil C51）等；工程形态如 `01_fourFlashLEDs`、`02_按键输入（中断）`、`06_TimeBase - STU`、`07_PWM_Output` 这类"STU(完善程序)"模板。
- **常见题型**：GPIO 点灯/流水灯、按键外部中断、定时器溢出中断、PWM 输出、USART 串口（查询/中断/DMA）、ADC 单通道/多通道、输入捕获、I2C/SPI、DMA 传输等。
- **板卡**：STM32F103VE 开发板；引脚/有效电平先看原理图与模板注释，不凭感觉。

## 铁律（优先级最高，冲突时压过用户其他"完善/优化"表述）

1. **不删除、不重写、不重构老师原有代码。**
   - 保留原文件所有已有代码、注释、函数名、函数签名、宏、类型、文件结构。
   - 只在空函数体 / TODO / 待完善处写入代码；需要新函数时，照同文件已有函数风格追加（如已有 `TIM6_Config` 就新增 `TIM7_Config`），并在原头文件做最小声明。
   - 不要整文件重写覆盖：先读原文件，再定点修改。动手前把将被改的文件备份到临时目录，用于确认"只增不删"和出错回退。
2. **"完善工程" = 按课堂要求补全作业，不是做工程加固。**
   - 不主动加：宏推导参数、`#if` 编译期断言、辅助函数、多层封装、返回值改造（`void` → `u8` 之类）、时钟/寄存器读回校验、失败回滚、防御式异常处理、防溢出、重构抽象、"性能优化"。
   - 忽略"修复潜在缺陷 / 边界检查 / 异常处理 / 可维护性"这类通用提示词；除非老师题目明确要求，否则不做。
   - 不新建文件、不改工程文件（`.uvproj/.uvopt`）、不动 `stm32f10x_conf.h`、启动文件、库文件；不删 `Obj/List` 等构建产物。
3. **保持原文件的物理风格。**
   - 编码：Keil 工程里的中文源码是 **GBK(ANSI) + CRLF**，绝不能用 UTF-8（Keil 里中文会乱码）；写入后用 GBK 解码校验。
   - 缩进：先看原文件（多为 Tab，也可能 4 空格），逐字沿用；大括号位置、空行习惯保持一致。
   - 注释：沿用原文件的模板块注释（如 `/********************************************************** ** 函数名: ...`），用简短中文说明功能/公式；不写大段 Doxygen、英文长注释、分点说明书。
4. **最终回复保持简洁，不要求贴代码。**
   - 用几行说明：改了哪些文件/函数、参数怎么算、编译结果、备份位置即可；改好的代码就在工程文件里，**不必把完整代码贴到聊天里**（用户明确要求"贴出来看看"时再贴）。
   - 提醒 Keil 若原本开着旧文件需关闭重开/Reload。

## 电子信息课程常用计算与判据（写进注释即可，别抽象成宏/函数）

- **时钟树**：板上 HSE 8MHz → PLL×9 = 72MHz；APB1 分频 2 时 PCLK1=36MHz，定时器时钟 = PCLK1×2 = 72MHz。
- **定时器溢出**：T = (PSC+1)×(ARR+1) / Tclk；`TIM_Prescaler = 分频系数-1`，`TIM_Period = 计数次数-1`，注释里写明算式（如 7200×2500/72MHz=0.25s）。
- **PWM**：频率 = Tclk / ((PSC+1)×(ARR+1))；PWM1 高电平有效占空比 = CCR/(ARR+1)（CCR=200、ARR=999 → 20%）。
- **中断**：NVIC 分组（如 Group2 → 抢占/响应各 0~3）；中断里只做"判断标志 → 清标志 → 翻转/置位"。
- **串口**：波特率 = fPCLK / (16 × USARTDIV)，按课堂给的配置直接写。
- **本课程板卡常见引脚**：LED1=PC5（低电平点亮）、蜂鸣器=PB0（高电平响）、LED2~4=PD8/PD9/PC13、TIM2_CH1~4=PA0~PA3、TIM6/TIM7 为基本定时器（仅更新中断）；最终以原理图/模板注释为准。

## 学生风格代码规范

### 可以做（课堂教过、能讲清楚）
- ST 标准外设库套路：`RCC_APB?PeriphClockCmd` → `GPIO_Init` → `XXX_Init` → `XXX_ITConfig` → `XXX_Cmd`；NVIC 三步走。
- 参数直接写字面值，配一句注释：`TIM_TimeBaseStructure.TIM_Prescaler = 7199; // 72MHz/7200=10kHz`。
- 简单的 `if`、`while`、`switch`、`for`。
- 模板/老师例程出现过的裸寄存器写法可沿用（例如 `GPIOC->ODR ^= GPIO_Pin_5;`）。
- 一个函数只做一件事；中断里只做"判断标志 → 清标志 → 翻转电平/置位"。
- 只在原 `app.h` 补几行函数原型、少量引脚宏（老师版本已有先例时）；`main.c` 若模板已写 `All_Init(); while(1);` 就不动。
- 需要新功能时用最直白的方法（如第二路定时器就复制第一路的写法，改 `TIM7 / PSC / ARR / IRQn` 即可）。
- 若工程里已有"学生版"改动，以那个风格为准继续补，不要拿工程规范去覆盖它。

### 不要做（一眼不像学生作业）
- 宏批量定义 + 自动推导（`(CLK/PSC)*(ARR)` 等多层宏）、`#if ... #error` 静态断言。
- 抽出 `static u8 TIM_TimeBase_Config(...)`、`NVIC_ConfigChannel(...)` 等公共辅助函数来合并两个外设。
- 把原 `void TIMx_Config(void)` 改成 `u8 ...` 并加 `return 0/1`、读 `RCC->APB1ENR` 校验、失败回滚。
- 新增 `LED_On/LED_Off/LED_Toggle/BEEP_On/...` 整套封装（除非原工程本来就是这种风格或题目要求）。
- 改动无关文件（`main.c`、`stm32f10x_it.h` 等）、把模板 `main` 重写一遍。
- 大量重命名、改格式（UTF-8 / 空格 / 换行）导致 diff 一大片。
- 引入 HAL/CMSIS 新 API、动态内存、设计模式、多层架构。
- 删除、注释掉、重排原有代码来"简化"。

### 对照示例（同一功能的两种写法）

**反例（过度工程，不要这样）：**
```c
#define TIM6_PRESCALER_VALUE  (TIMEBASE_CLK_HZ / TIMEBASE_CNT_CLK_HZ)
#if (TIM6_PERIOD_VALUE > 65536UL)
  #error "..."
#endif
u8 TIM6_Config(void) {
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM6, ENABLE);
    if ((RCC->APB1ENR & RCC_APB1Periph_TIM6) == 0) return 0;   /* 读回校验，别加 */
    ...
    return 1;
}
```

**正例（学生版，照这个来）：**
```c
/**********************************************************
** 函数名: TIM6_Config
** 功能描述: 定时器6配置（控制LED，每0.25s中断一次）
** 输入参数: 无
** 输出参数: 无
** 说明：溢出时间 t=(7200*2500)/72000000s=0.25s
   每0.25s翻转一次LED，亮0.25s、灭0.25s，每秒闪2次
***********************************************************/
void TIM6_Config(void)
{
	TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

	RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM6, ENABLE);//使能TIM6时钟

	TIM_TimeBaseStructure.TIM_Prescaler = 7199;       //预分频：72MHz/7200=10kHz
	TIM_TimeBaseStructure.TIM_Period = 2499;          //计2500次，10kHz下就是0.25s
	TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
	TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
	TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
	TIM_TimeBaseInit(TIM6, &TIM_TimeBaseStructure);

	TIM_ClearITPendingBit(TIM6, TIM_IT_Update);       //清掉初始化时产生的更新标志
	TIM_ITConfig(TIM6, TIM_IT_Update, ENABLE);        //使能更新中断
	TIM_Cmd(TIM6, ENABLE);                            //启动TIM6
}
```
```c
void TIM6_IRQHandler(void)
{
	if (TIM_GetITStatus(TIM6, TIM_IT_Update) != RESET)//判断是否是TIM6更新中断
	{
		TIM_ClearITPendingBit(TIM6, TIM_IT_Update);//清除中断标志
		LED_GPIO_PORT->ODR ^= LED_GPIO_PIN;//翻转PC5电平
	}
}
```

## 工作流程

1. **读工程**：列出 `User/` 下源文件（`main.c`、`app.c`、`app.h`、`stm32f10x_it.c/h`、`stm32f10x_conf.h`）；读老师模板的函数头注释、已有函数，以及学生已改的部分（若已有学生版写法，一律以它为准）。
2. **查硬件**：引脚/有效电平和原理图或已核对结论对齐；模板注释自相矛盾时以硬件和代码为准，并在回复里提一句。
   - 本课程板卡常见：LED1=PC5（低电平亮）、蜂鸣器=PB0（高电平响）、LED2~4=PD8/PD9/PC13、TIM2_CH1~4=PA0~PA3；USART1=PA9/PA10、USART2=PD5/PD6。
   - 可选：若注释含混且 `Obj/*.o` 是旧完整版产物，可用 `fromelf -c` 反汇编确认原例程参数；仅用于确认参数，不改代码风格。
3. **定方案**：写清每个空函数要填什么（定时器/引脚/分频/周期/中断优先级/中断里做什么）；参数用公式算好。"每秒 N 次"按周期次数理解时，翻转间隔 = 1/(2N) 秒，并在注释里写下算式。
4. **备份原文件**：放纯英文临时目录（如 `.workbuddy/tmp/...` 或 `%TEMP%`），不要放进工程。
5. **定点补全**：只替换空函数体 / 在同类函数旁追加 / 在头文件加必要原型；其他文件不动。保存为 **GBK + CRLF**，保持原缩进与注释风格。
6. **编译验证**：找到工程 `.uvproj`，用 Keil 命令行编译（本机 `D:/Dr.YAN/keil5/UV4/UV4.exe`，中文路径可直接编译）：
   `UV4.exe -r "<工程.uvproj>" -t "<target名>" -o "<临时日志>" -j0` → 应为 `0 Error(s), 0 Warning(s)`。
   - 若参数/宏名报错，先查本工程库头文件的实际宏名（不同库版本宏名可能不同），不要乱猜。
   - 若用户 Keil 正开着，提醒关闭/重开或点 Reload：Keil 编辑器不自动刷新外部修改，旧缓冲区保存会把代码覆盖回旧模板。
7. **自检**：
   - 老师原有代码是否全部还在？diff 是否只有新增/填空？
   - 是否出现宏推导、`#if` 检查、辅助函数、返回值改造、无关文件修改？有则改回简单写法。
   - 注释是否简短中文、缩进/编码与原文件一致？
8. **交付**：回复里简短说明（改了哪些文件/函数、参数公式、编译结果、备份位置），提醒 Keil 重新打开查看；需要时用 `present_files` 展示改动文件。不必主动贴完整代码。

## 常见坑

- 原 `app.h` 保护宏是 `__APP__H__INCLUDED__` 时不要顺手改名（规范化不是作业要求）。
- `stm32f10x_it.h` 没声明中断函数也能链接（startup 里是弱符号），模板没要求就别乱加。
- `TIM_TimeBaseInit` 会写 EGR 置更新标志：模板/学生版若本来有 `TIM_ClearITPendingBit` 就保留（避免一使能中断就误进一次），别把它删了或改成别的。
- 库版本差异：本课程库（STM32F10x StdPeriph 旧版）时钟分频字段宏是 `TIM_CKD_DIV1`，不是 `TIM_ClockDivision_Div1`。
- 电子信息课程题（定时器/串口/ADC/PWM 等）不要套网络/工程化结构；不要因为"完善"就顺手重构或改成 HAL 库。
- 仿真/验证时不要动原工程配置（如 `.uvopt` 的调试设置）；需要试验就复制一份临时工程。`UV4 -r` 会刷新 `Obj/demo.hex`，属正常构建，不要手删旧产物。
- 用户说"没看到补全 / 没写代码"时：先确认磁盘文件（大小/行数/修改时间）确实已写入，再判断是 Keil / 预览面板缓存，而不是重写一遍。
- 不要在回复里长篇讲"工程规范 / 健壮性 / 边界检查"，也不要输出与作业无关的代码。

## 参考资料

- `references/prompt-template.md`：一段可直接复制到任何 AI 的独立提示词（面向电子信息类专业课程作业）。
