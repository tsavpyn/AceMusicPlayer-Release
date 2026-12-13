# AceMusicPlayer

一款使用C++/D3D12复刻的《空战奇兵8：希孚之翼》音乐播放器。

[下载发行版](https://github.com/tsavpyn/AceMusicPlayer-App/releases)

## 功能

- 3D 沙盘、动态镜头、波形与频谱显示，支持播放／暂停、切歌、定位、循环和随机播放。
- 支持 WAV、MP3、FLAC、M4A、AAC。
- 自动识别游戏原版曲目，应用对应曲名、分类与运镜。
- 支持导入其他音乐。
- 16 个自定义播放列表，每个最多 60 首，支持改名、增删、排序与试听。

## 使用与配置要求

需要 **64位 Windows 10/11 和支持 Direct3D 12 的显卡**。3D 场景会占用 GPU 资源，运行不流畅时可在 `SETTINGS → GRAPHICS`
调低分辨率或画质。

在 [Releases](https://github.com/tsavpyn/AceMusicPlayer-App/releases) 中下载安装版或便携版。

- **安装版（`*-Setup.exe`）**：运行安装程序进行安装。
- **便携版（`*.zip`）**：完整解压后运行 `AceMusicPlayer.exe`。

本软件**不提供音乐文件**，请自行准备音乐文件。

## 添加音乐

1. 启动软件，进入 `SETTINGS → DATA`，通过页面按钮打开 `config.ini`。
2. 在 `[Music]` 中填写音乐目录，保存文件。例如：

   ```ini
   [Music]
   music_search_dir=D:/Music
   music_search_dir_depth=3
   ```

3. 返回 `SETTINGS → DATA`，选择刷新（`Refresh`），等待后台扫描完成。首次分析可能需要一些时间。
4. 返回主菜单，依次选择 `MUSIC → MUSIC` 进入播放页。

多个目录用分号分隔，例如 `D:/Music; E:/OST`。扫描深度 `0` 表示仅当前目录，`3` 表示包含三层子目录，`-1` 表示不限深度。默认目录是数据目录下的
`UserData/audio`；便携版也可直接把音乐放进解压目录中的该文件夹。

游戏原版曲目识别依据音频内容，不依赖文件名；剪辑、变速、改编或不同母带可能无法识别，但仍可作为普通音乐播放。新增音乐或修改目录后，再到
`DATA` 刷新即可。

## 更新

- **安装版**：配置、播放列表与缓存保存在 `%LOCALAPPDATA%\AceMusicPlayer`。升级安装保留用户数据，卸载也不会删除该目录。
- **便携版**：配置与 `UserData` 保存在程序目录。退出软件后，将新版完整覆盖解压到原目录，保留自己的 `config.ini`、`UserData` 与
  `portable.flag`。

## 关于

本项目为非官方作品，与《Ace Combat 8: Wings of Theve》及其权利方无关联。仅供个人使用和学习研究目的，非商业用途。相关游戏素材、商标与音乐的权利归各自权利方所有；第三方组件许可见软件包内的 `licenses`。
