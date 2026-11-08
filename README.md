![Screenshot of Egregoria 1](assets/screen2.jpg)
![Screenshot of Egregoria 2](assets/screen3.jpg)
![Screenshot of Egregoria 3](assets/screen5.jpg)
![Screenshot of Egregoria 3](assets/screen1.jpg)

[![Build status](https://github.com/Uriopass/Egregoria/workflows/rust-build/badge.svg)](#)
[![Discord](https://img.shields.io/discord/709730057949544488?label=discord)](https://discord.gg/CAaZhUJ)

### 以下翻译于原作者

# Egregoria

Egregoria 是一款独立城市建造游戏，主要灵感来自《城市：天际线》。  
每个个体都有自己独立的思维模型，意味着每一个行动都很重要，并且会影响环境。  
Egregoria 专注于城市的社会经济方面，并包含物流元素。  
游戏仍处于早期开发阶段，但你可以先体验游玩，并通过 [issues](https://github.com/Uriopass/Egregoria/issues) 或 [Discord](https://discord.gg/CAaZhUJ) 提供反馈。  

由于它是开源的，希望更多人能参与到游戏的开发中来。  
模组支持是我们想要的，但目前还没有找到合适的设计方案。

## 如何游玩

[GitHub Wiki](https://github.com/Uriopass/Egregoria/wiki/Introduction-Guide) 上有一份简短的教程可以帮助你上手。

## 开发日志

我在这里记录 Egregoria 的开发历程：[开发博客](http://douady.paris/blog/index.html)。

## 构建项目

### Git LFS

本项目使用 Git LFS 来管理资源文件，因此如果你想自行构建副本，需要先安装 [Git LFS](https://git-lfs.github.com/)。

安装完成后，可以克隆仓库并拉取资源：

bash

git clone https://github.com/Uriopass/Egregoria 

cd Egregoria

git lfs pull

### Windows / Mac

我个人使用 Windows 10 和 Mac OS 10.11，只要安装了 [Rust 工具链](https://www.rust-lang.org/tools/install)，编译就没有问题。

bash

cargo run --release

别忘了加上 `--release` 参数，否则游戏会非常慢。  
别忘了拉取 LFS 文件，否则游戏会因为找不到文件而崩溃。

### Ubuntu/Debian（x11 环境）

需要安装一些依赖库：
sudo apt-get install libasound2-dev libudev-dev pkg-config libx11-dev

cargo run --release

别忘了加上 `--release` 参数，否则游戏会非常慢。  
别忘了拉取 LFS 文件，否则游戏会因为找不到文件而崩溃。

GitHub Actions 会在 Ubuntu 上自动测试构建。

## 为什么叫 Egregoria？

“Egregore” 是一种由群体的思想构成并反过来影响群体思想的自主心灵实体。  
它代表了最纯粹的涌现现象——个体汇聚在一起，形成一股集体的力量。

## 致谢

- [`@dabreegster`](https://github.com/dabreegster)：在地图模型方面提供了灵感
- PBR 着色器改编自 [LearnOpenGL](https://learnopengl.com/PBR/Theory)

