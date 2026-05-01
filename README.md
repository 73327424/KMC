# Keppy 的 MIDI 转换器（已弃用）
<p align="center">
  <u><b><a href="https://github.com/SonoSooS">SonoSooS</a> 正在从头开始重写它。</b></u>
  <br /><br />
  <a href="http://www.softpedia.com/get/Multimedia/Audio/Audio-Convertors/Keppy-s-MIDI-Converter.shtml#status"><img src="http://s1.softpedia-static.com/_img/sp100free.png?1" /></a>
  <br />
  一个功能齐全的 MIDI 转 WAV 转换器，完全免费！
</p>

## Discord 上的 Keppy 更新服务器
我也会在 Discord 上发布我的更新，让大家 24/7 随时了解最新动态！
立即加入：https://discord.gg/jUaHPrP

## 我想贡献翻译！
点击 [此链接](TRL.md) 并按照指南操作。

## 我可以在我的程序中使用你的程序源代码吗？
当然可以，但你需要遵守一些"规则"。

你可以做的：
- 使用部分代码到你的应用程序中。（只要你注明我、BASS.NET 和 Un4seen 的版权）
- 在 GitHub 以外的网站上分享代码。（同样，和前面一样）
- 为其他操作系统创建转换器的移植版本，如 Linux、Mac OS X、Amiga 等... 任何 Windows 以外的操作系统。也允许移植到移动端。（见下文进一步说明）

你不可以做的：
- 克隆转换器的源代码，然后将其名称更改为"*(你的名字)* 的 MIDI 转换器"。我的意思是，你为什么要这样做？
- 用不同的编程语言创建转换器的移植版本，但支持 Windows。已经有一个 Windows 版本了，就是这个。

## 你是从哪里得到的灵感？
这本来应该是 [Free MIDI to MP3 Converter](http://mp3-tools.com/free-midi-to-mp3-converter.html) 的克隆版本，然后我改变了自己，有了制作我自己转换器的想法。

## Windows SmartScreen 告诉我这个应用可能会感染我的电脑。你想窃取我的数据吗？？？
那我为什么要把 KMC 发布在 GitHub 上，等着被他们起诉？我现实生活中已经有金钱问题了，不需要在互联网上再惹麻烦。
总之不，我不是，这个应用完全安全。源代码甚至都在线。如果你不相信我的话，可以看看。

## 如何在不安装的情况下获取转换器？
Keppy 的 MIDI 转换器也有便携版。[看看这里](https://github.com/KaleidonKep99/Keppys-MIDI-Converter/releases)。

## 有 Linux 和 Mac OS X 的版本吗？
曾经有一个 Java 版本，但它已经非常过时了。不过 KMC 可以在 Wine w/ Mono 下运行。

## 系统要求（已编译的程序）
- Windows Vista SP1 或更高版本。
- 256MB 内存。
- 兼容 DirectX 8+ 的声卡。（推荐使用 Vista 驱动程序，但支持 XP WDM）
- [Microsoft .NET Framework 4.5。](https://www.microsoft.com/zh-cn/download/details.aspx?id=30653)

## 系统要求（编译程序）
- Windows 7 SP1 或更高版本。
- 2GB 或更多内存。
- Microsoft Visual Studio 2017。（或更高版本，由你选择）
- [BASS.NET](http://www.bass.radio42.com/) 作者 Radio42。

## 致谢
- 感谢 Ian Luck 提供的出色的 BASS 库！在这里看看它们：[Un4seen 网站](http://www.un4seen.com/)
- 感谢 Radio42 提供的 BASS.NET 封装器，让我能够基于 BASS 库开发 VB.NET/C# 应用！链接：[BASS.NET](http://www.bass.radio42.com/)
- 感谢 365Icons 的 Jonathan 提供了用于语言选择器的精美图标集！你可以在这里找到图标集：[点击我](http://365icon.com/icon-styles/ethnic/classic2/)
- 感谢 wyDay 提供的 VistaMenu，我用它来为默认 MainMenu 控件添加图标（MenuStrip 是垃圾）。在这里下载：[点击我](https://wyday.com/vistamenu/)

## 使用的 NuGet 包
- [Costura.Fody](https://github.com/Fody/Costura)
- [Resource.Embedder](https://github.com/MarcStan/Resource.Embedder)
- [WindowsAPICodePack](https://github.com/aybe/Windows-API-Code-Pack-1.1)
