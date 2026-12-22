# NoiseLedger: Spectrum Analyzer - 局限性

由开发者（lapnito.cz s.r.o.）维护。已于 2026-11-27 与应用商店信息核对。

NoiseLedger 是一款用手机内置麦克风估算声级的应用，不是经过认证的测量仪器。

## NoiseLedger 准不准？

NoiseLedger 的读数是近似值，不同设备之间会有差异，因为应用使用的是手机内置麦克风。Google Play 页面建议用校准向导来改善读数。该页面中关于精度的说明是："This is a useful indicator, not a certified instrument."（这是一个有用的参考指标，不是经认证的仪器）。

## NoiseLedger 能用于法律或职业合规测量吗？

不能。法律、职业合规或安全攸关的测量，请使用经过校准的 Class 1 或 Class 2 声级计。这一免责声明写在 Google Play 页面中，同样适用于噪音剂量计。开发者的 README 补充说，导出结果有时可被接受为非正式证据，但正式的法律或监管工作需要经过校准的 Class 1 或 Class 2 仪器。

## NoiseLedger 的读数什么时候不可靠？

NoiseLedger 在量程的最安静和最响两端最不可靠。开发者为 iPhone 编写的 README 给出了以下界限：

- 低于约 30 dB 时，麦克风的本底噪声占主导。安静的房间可能显示约 35 dB。
- 高于约 110 dB 时，麦克风会削波。发生这种情况时，应用的削波检测会发出警告。
- 在 40 到 95 dB 之间，README 称校准后读数误差在 2 到 3 dB 以内。

商店页面没有给出精度数据。README 中的数字应视为开发者的参考说明，而不是经认证的技术规格。

## NoiseLedger 会录音吗？

不会。NoiseLedger 只对音频做实时分析，从不录制、保存或上传。你无法回放某次事件的声音。报告显示的是声级和时间，而不是噪音的具体内容。

## NoiseLedger 能在多台设备间同步吗？

不能。NoiseLedger 没有账号也没有云端，所以测量数据只保存在一台设备上。要转移数据，可导出 PDF、CSV 或 PNG。

## 商店没有说明哪些信息？

- 最低 Android 版本：商店页面未说明
- 下载大小：商店页面未说明

## 什么情况下应该用其他工具？

当测量结果必须在法律、监管或安全场合站得住脚时，请选择经过校准的 Class 1 或 Class 2 声级计。
