<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=gradient&customColorList=6,11,20&text=Industrial%20Automation&desc=%E5%B7%A5%E4%B8%9A%E6%A3%80%E6%B5%8B%E8%AE%BE%E5%A4%87%E8%BD%AF%E4%BB%B6%20%C2%B7%20%E5%9B%BA%E4%BB%B6%E2%86%94%E4%B8%8A%E4%BD%8D%E6%9C%BA%E2%86%94%E8%A7%86%E8%A7%89%E5%88%86%E6%8B%A3&descSize=18&animation=fadeIn&fontSize=42&fontColor=ffffff" width="100%" />

### pangpang123p
**工业检测全栈开发** — 让每一块板卡、每一台设备都有靠谱的软件

<a href="https://readme-typing-svg.demolab.com">
  <img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+SC&weight=600&size=22&duration=2800&pause=1000&color=58A6FF&center=true&vCenter=true&multiline=false&repeat=true&lines=%E5%B5%8C%E5%85%A5%E5%BC%8F%E5%9B%BA%E4%BB%B6+RISC-V+MCU;%E4%B8%B2%E5%8F%A3%E5%8D%8F%E8%AE%AE%E4%B8%8E%E6%B5%8B%E8%AF%95%E5%8F%B0%E4%B8%8A%E4%BD%8D%E6%9C%BA;%E5%B7%A5%E4%B8%9A%E8%A7%86%E8%A7%89%E6%A3%80%E6%B5%8B%E5%88%86%E6%8B%A3%E7%B3%BB%E7%BB%9F;PyQt+%2F+Qt+%2F+WinForms+%E6%A1%8C%E9%9D%A2%E5%B7%A5%E7%A8%8B" alt="Typing SVG" />
</a>

<img src="https://komarev.com/ghpvc/?username=pangpang123p&style=flat-square&color=blueviolet&label=%E8%AE%BF%E5%AE%A2" alt="visitor"/>

</div>

---

## 👨‍🏭 关于我

```text
常驻领域   工业自动化 / 机器视觉检测 / 嵌入式仪器
当前专注   太赫兹检测分拣产线的软硬件闭环
坐标       中国 · 上海
风格       从固件寄存器到上位机报表，一条链路全打通
```

习惯把**产线现场的真实问题**拆成软件能解决的样子：
- 板卡行为对不对 → **协议测试台上位机**逐项验证
- 现场数据难回溯 → **离线报表工具**按班次口径补生成
- 数据导出怕出错 → **全量校验 + 哈希比对 + 原子替换**，宁可不导也不导错

---

## 💼 精选工程

> 均为工业现场落地项目，此处仅展示技术方向，不含项目资料。

| 工程 | 类型 | 做了什么 | 技术亮点 |
|------|------|----------|----------|
| 🔭 **工业视觉检测分拣系统** | C# 上位机 | 成像 SDK ↔ 判图 ↔ PLC 剔除 ↔ 班次统计的完整产线闭环 | `.NET Framework 4.8` `Modbus` `UDP` `NPOI` `Serilog` |
| 🧪 **板卡协议测试台** | Python 上位机 | 异步串口驱动、自定义二进制协议解析、心跳守护、自动化用例执行与日志导出 | `PyQt5` `QSerialPort` `PyInstaller` |
| 📊 **生产报表离线补生成** | Python 桌面工具 | 解析现场日志，按白班/夜班口径离线补齐 Excel 报表 | `PyQt6` `openpyxl` `QThread` |
| 🗃 **光谱数据导出工具** | Python 桌面工具 | SQLite 与导出脚本全量匹配检查，SHA256 校验 + 原子替换，导出可信可复现 | `PyQt5` `SQLite` `pytest` |
| ⚙️ **剔除控制板固件** | 嵌入式 RISC-V | 信号采集、Flash 参数存储、串口 CLI、剔除判据实现与协议文档 | `CH32V007` `C` `MounRiver` |
| 🖥 **检测线 HMI** | C++/Qt | 无边框自绘界面、流程动画、登录权限控制 | `C++` `Qt` `CMake` |

---

## 🛠️ 技术栈

**语言**
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)

**桌面 GUI**
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Qt](https://img.shields.io/badge/Qt/C%2B%2B-41CD52?style=flat-square&logo=qt&logoColor=white)
![WinForms](https://img.shields.io/badge/.NET%20WinForms-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**嵌入式与工业通信**
![RISC-V](https://img.shields.io/badge/CH32V%20·%20RISC--V-DC143C?style=flat-square)
![UART](https://img.shields.io/badge/自定义串口协议-8A2BE2?style=flat-square)
![Modbus](https://img.shields.io/badge/Modbus--RTU/PLC-F39C12?style=flat-square)
![UDP/TCP](https://img.shields.io/badge/UDP%20·%20TCP-009688?style=flat-square)

**数据与工程化**
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![openpyxl](https://img.shields.io/badge/openpyxl-2CA02C?style=flat-square)
![PyInstaller](https://img.shields.io/badge/PyInstaller-3776AB?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

---

## 📊 GitHub 统计

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=pangpang123p&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=1F6FEB&text_color=C9D1D9&locale=cn" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pangpang123p&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&locale=cn&langs_count=8" height="165" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=pangpang123p&hide_border=true&background=0D1117&ring=58A6FF&fire=F97316&currStreakLabel=58A6FF" height="165" />
  <img src="https://github-profile-trophy.vercel.app/?username=pangpang123p&no-frame=true&row=1&column=6&theme=discord&no-bg=true" height="165" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pangpang123p/pangpang123p/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/pangpang123p/pangpang123p/output/github-contribution-grid-snake.svg" alt="snake" />
  </picture>
</div>

---

## 📫 联系我

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-pangpang123p-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/pangpang123p)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maweisheng10134@163.com)

**有工业检测、上位机、嵌入式固件相关的想法，欢迎交流 🤝**

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=gradient&customColorList=6,11,20&section=footer" width="100%" />
