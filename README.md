# -YDpen-Video-Player

一个运行在有道词典笔自带 miniapp 框架（Falcon / aiot-vue-cli）里的第三方本地视频播放器。

A third-party local video player that runs inside the miniapp framework shipped with Youdao dictation pens.

简介

VideoPlayer 用 GStreamer + waylandsink 在词典笔屏幕上播放 /userdisk 下的本地视频：支持 0.5x–3x 变速且音调不变，会自动把声音切到当前可用的输出设备（蓝牙 A2DP 耳机 / Type-C 耳机 / 外放），并内置一个触摸菜单（退出、快退/快进 10 秒、进度条跳转、倍速切换）。

实机截图

在压缩包里，下载解压后可查看。

功能特性

文件浏览：从 /userdisk 开始浏览目录；显示文件/文件夹大小；触摸滑动列表，点击文件夹进入、点击视频播放。

视频播放：GStreamer 原生管线 + waylandsink；支持 MP4/M4V/MOV/3GP（qtdemux）、MKV/WebM（matroskademux）以及其他由 playbin 处理的格式。

触摸菜单：播放时点击屏幕暂停并打开功能菜单：

退出：停止播放并返回文件列表

快退 10s / 快进 10s

播放 / 重播

进度条：点击任意位置跳转

倍速：0.5x、1.0x、1.25x、1.5x、2x、3x（scaletempo 变速不变调）

显示当前时间 / 总时长

图片查看：点击图片可全屏查看。

文件导入：“开启导入”会在 8080 端口启动一个局域网 HTTP 服务，电脑浏览器打开界面即可上传/浏览 /userdisk 下的文件。

音频路由：自动检测蓝牙 A2DP（bluealsa:DEV=<mac>,PROFILE=a2dp）、USB 数字耳机（tc_digital）、Type-C 模拟耳机（tc_analog）或外放（speaker），在播放中每 2 秒重新检测一次并在设备变化时自动重起管线。

亮屏保持：播放/查看图片期间保持屏幕常亮。

运行环境与前置条件

有道词典笔，已开启 ADB 调试并授权电脑；adb shell 可用，且系统自带 miniapp_cli。

实测机型：有道词典笔 P5.1（Almond 平台，RK3566，系统版本 3.5.1）。其他机型/固件未测试。

本仓库不包含开启 ADB、root 或刷固件的方法，请按你的设备情况自行准备运行环境。

使用方法

把视频放在 /userdisk 下任意目录（可直接用文件管理器、adb push，或应用内“开启导入”上传）。

在“视频播放器”里点击文件夹进入，点击视频文件开始播放。

播放中点击屏幕会暂停并弹出菜单（退出 / 快退10s / 播放（重播） / 快进10s / 进度条 / 倍速）。

播放结束会显示“重播”；可直接点进度条或快退后继续。

声明

本项目几乎完全由 Deepseek V4.1 Flash 完成。

Introduction

VideoPlayer plays local videos under /userdisk on a Youdao dictation pen using GStreamer + waylandsink. It supports 0.5x–3x playback with unchanged pitch, automatically routes audio to the active output (Bluetooth A2DP headset / Type-C headset / speaker), and provides an on-screen touch menu (exit, ±10 s seek, progress-bar seek, speed selection).

Example Screenshots

Inside the zip,can be viewed after being de-ziped.

Features

File browser: starts at /userdisk, shows sizes, supports touch-drag scrolling; tap a folder to enter, tap a video to play.

Playback: native GStreamer pipeline + waylandsink; MP4/M4V/MOV/3GP (qtdemux), MKV/WebM (matroskademux), and other formats handled by playbin.

Touch menu (tap the video while playing to pause and open it):

Exit (stop and go back to the file list)

−10 s / +10 s seek

Play / Replay

Progress bar: tap to seek

Speed: 0.5x, 1.0x, 1.25x, 1.5x, 2x, 3x (pitch-preserving via scaletempo)

current time / duration

Image viewer: tap an image to view it full-screen.

File import: “开启导入” starts a LAN HTTP server on port 8080; open the shown URL in a desktop browser to upload/browse files under /userdisk.

Audio routing: detects Bluetooth A2DP (bluealsa:DEV=<mac>,PROFILE=a2dp), USB digital headset (tc_digital), Type-C analog headset (tc_analog), or speaker (speaker), re-checks every 2 s while playing, and restarts the pipeline when the output changes.

Keep screen on while playing/viewing images.

Requirements

A Youdao dictation pen with ADB debugging enabled and authorised for your computer, an accessible adb shell, and the built-in miniapp_cli.

Tested device: Youdao dictation pen P5.1 (Almond platform, RK3566, firmware 3.5.1). Other models/firmwares are untested.

This repository does not include any method for enabling ADB, gaining root, or flashing firmware.

Usage

Put videos anywhere under /userdisk (via the file manager, adb push, or the in-app import page).

In VideoPlayer, tap a folder to enter it and tap a video to play it.

While playing, tap the screen to pause and open the menu (Exit / −10 s / Play (Replay) / +10 s / progress bar / speed).

At the end of playback the menu shows “重播” (Replay); seek from the progress bar or after rewinding to play again.

Acknowledgements

This project is almost completely created by Deepseek V4.1 Flash.
