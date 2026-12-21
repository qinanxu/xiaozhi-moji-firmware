# 小智 Moji 音乐固件（Movecall Moji ESP32-S3）

自编译的小智语音助手固件，在官方固件基础上加入**在线音乐点歌**能力：唤醒后说「放首歌」「来一首刘若英的后来」即可播放，同时保留原有语音对话与**智能家居设备控制**（与 Home Assistant 打通）。

- 板型：`movecall-moji-esp32s3`
- 固件版本号：`9.9.9`（故意用高版本号阻止官方 OTA 把固件刷回原版）
- 音乐服务地址（编译时写死）：`http://192.168.3.20:8080`（Home Assistant 上跑的「小智音乐点歌服务」加载项）
- 上游项目：`Maggotxy/xiaozhi-esp32-music` 分支 `1.8.5-m2`

> 注意：固件里烧死了局域网音乐服务地址，换网络环境需要改代码重新编译，或把 HA 改成同样的 `192.168.3.20:8080`。

## 文件说明

| 文件 | 大小 | 用途 |
| --- | --- | --- |
| `app-v999.zip` | 2.21 MB | **OTA 包**，只含应用分区（`xiaozhi.bin` + `ota_data_initial.bin`） |
| `moji-music-fw.zip` | 2.45 MB | **全量包**，含 bootloader / 分区表 / 应用 / 模型文件，首次刷机或从原厂固件切换时用 |
| `official-2.6.0-merged-binary.bin` | 9.59 MB | 官方 2.6.0 **整片镜像**，用于**回退到原厂状态** |

SHA256：
```
9ef2b67d1782b0e11ab2203fbc43db55bbd4a3a3d7e2a2e9c8682b7e3714b57f  app-v999.zip
f74c55ddc8662ef1b78168cffb97edd6549e3e35dd848c1480a5812f2c90e2a9  moji-music-fw.zip
6905cc61bac344ec4754c3c60e7923d33a88eb21fc8d44b65910c27a63a9e94b  official-2.6.0-merged-binary.bin
```

## 烧录前必做：备份原厂固件

```bash
# Windows 下（COM7 换成你的串口）
esptool --port COM7 read-flash 0 0x1000000 moji-backup-16MB.bin
```

16 MB 全量备份可用 `write-flash 0 moji-backup-16MB.bin` 整片还原，是最稳的后悔药。

## 烧录方式一：全量包（推荐首次刷）

解压 `moji-music-fw.zip`，按包内文件地址烧录（esptool v5）：

```bash
esptool --chip esp32s3 --port COM7 --baud 921600 write-flash \
  --flash-mode dio --flash-freq 80m --flash-size 16MB \
  0x0      bootloader.bin \
  0x8000   partition-table.bin \
  0xd000   ota_data_initial.bin \
  0x100000 xiaozhi.bin
```

部分 ESP-IDF 版本要求 `write-flash` 后面先写参数再写 `地址 文件`，按你本地 esptool 的提示调整顺序即可。

## 烧录方式二：OTA 包（已有音乐固件时的增量升级）

只烧应用分区：

```bash
esptool --chip esp32s3 --port COM7 --baud 921600 write-flash 0x100000 xiaozhi.bin
esptool --chip esp32s3 --port COM7 --baud 921600 write-flash 0xd000   ota_data_initial.bin
```

## 回退到官方原厂

```bash
esptool --chip esp32s3 --port COM7 --baud 921600 write-flash 0x0 official-2.6.0-merged-binary.bin
```

或用自己之前备份的 16 MB 镜像整片还原：

```bash
esptool --chip esp32s3 --port COM7 --baud 921600 write-flash 0x0 moji-backup-16MB.bin
```

## 配套音乐服务

固件本身不带歌曲，需要局域网里有一个点歌接口服务（Home Assistant 加载项）：

- 仓库：https://github.com/qinanxu/xiaozhi-music-addon
- 在 HA「应用商店 → 仓库」里加入上面的地址，安装「小智音乐点歌服务」即可，默认监听 `8080`。

## 串口与按键

- 串口：`COM7`（设备 IP `192.168.3.84`）
- 进入下载模式：按住 BOOT 键再按一下 RST，松开 RST 后再松开 BOOT