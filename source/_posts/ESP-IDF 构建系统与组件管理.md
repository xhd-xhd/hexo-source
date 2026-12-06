---
title: ESP-IDF 构建系统与组件管理
date: 2026-12-07 00:30:59
tags: [ESP-IDF, ESP32, CMake]
categories:
  - 嵌入式
author: xhd
index_img: /img/else/shell.jpg
---

前几天让 AI 用 ESP-IDF 的现有组件驱动了一块 ST7735 LCD。晚上翻了翻工程目录，感觉不踏实，都是直接交给ai的，很多概念都很模糊，没有拿捏的感觉，不痛块，且最近经常会使用idf开发esp32，所以还是想弄清这些文件各自管什么。于是详细看了一些乐鑫文档，问了gpt，感觉掌握的差不多了，对idf的开发方式由大概的理解和把握了。

<!-- more -->

## 1. `sdkconfig` 保存工程配置

这跟我前面写过的 Linux Kconfig 是一套思路。用 `idf.py menuconfig` 改选项，结果保存到 `sdkconfig`，构建时再生成 C/C++ 能用的 `sdkconfig.h`。比如开启 PSRAM 后，代码里就可以用对应的 `CONFIG_` 宏判断。

## 2. 根目录的 `CMakeLists.txt` 是工程入口

常规项目基本是固定写法。先加载 ESP-IDF 的构建脚本，再用 `project()` 启动工程配置。

```cmake
cmake_minimum_required(VERSION 3.22)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(esp32s3_tft_test)
```

## 3. 每个组件有自己的 `idf_component.yml`

清单放在哪个组件目录下，就给哪个组件声明依赖。

| 给谁声明依赖 | 清单放在哪 | 创建清单的命令 |
| --- | --- | --- |
| `main` 要用 ST7735 驱动 | `main/idf_component.yml` | `idf.py create-manifest` |
| 自己写的 `my_uart` 要用外部组件 | `components/my_uart/idf_component.yml` | `idf.py create-manifest --component=my_uart` |

比如 LCD 驱动是 `main` 要用的，就在 `main/idf_component.yml` 的 `dependencies` 下写 `waveshare/esp_lcd_st7735`。如果是 `my_uart` 要用外部组件，就改 `my_uart` 自己那份清单。清单也可以直接手写。

`components/` 放自己维护的源码，比如 `my_uart`。`managed_components/` 放组件管理器按清单下载的源码，比如这个 ST7735 驱动。[乐鑫组件管理器文档](https://docs.espressif.com/projects/esp-idf/zh_CN/v6.1/esp32s3/api-guides/tools/idf-component-manager.html)

## 4. CMake 先生成规则，Ninja 再按规则编译

第一次跑 `idf.py build`，可以把过程分成三步：

1. **配置**。CMake 读取工程和组件的 `CMakeLists.txt`，确定有哪些组件、它们依赖谁、各自要编哪些源文件。
2. **生成**。CMake 把这些信息写成 `build/build.ninja` 等构建文件。
3. **编译和链接**。Ninja 按规则调用编译器和链接器，ESP-IDF 再生成可以烧录的镜像。

比如只改了 `uart.c` 的函数体，旧规则已经知道要编这个文件，Ninja 按原来的规则重编就行。但如果用 `SRC_DIRS` 扫描源文件，往目录里放了一个新的 `uart_dma.c`，旧规则里可能还没有它。这时跑 `idf.py reconfigure`，让 CMake 重新配置、扫描源文件并生成规则，再用 `idf.py build` 把新文件编进去。

## 5. CMake 和 YAML 都能声明组件依赖

组件已经在 SDK 或项目目录里，就可以在 `CMakeLists.txt` 里用组件名声明依赖。需要组件管理器按来源和版本取得组件，就把依赖写进 `idf_component.yml`。一个组件可以同时用这两种方式。比如 `my_led` 在 CMake 里依赖本地的 `my_uart` 和 SDK 的 `esp_timer`，在清单里依赖需要下载的 `led_strip`。
```cmake
idf_component_register(
    SRCS "my_led.c"
    INCLUDE_DIRS "include"
    REQUIRES my_uart esp_timer
)
```

只有 `.c` 文件用到的依赖，可以写 `PRIV_REQUIRES`。公开头文件也要用到，就写 `REQUIRES`，这样别的组件包含这个头文件时，也能找到它依赖的头文件。

从乐鑫注册表或 Git 自动拉取的组件，我会写在 `idf_component.yml` 里。这里还能顺手指定版本：

```yaml
dependencies:
  espressif/led_strip:
    version: "^3.0.0"
    require: public
```

`require: public` 对应 CMake 里的 `REQUIRES`。

| 写法 | 含义 |
| --- | --- |
| `"*"` | 任意版本 |
| `"1.0.0"` 或 `"==1.0.0"` | 固定为 `1.0.0` |
| `">=1.0.0,<2.0.0"` | 大于等于 `1.0.0`，小于 `2.0.0` |
| `"^1.2.3"` | 大于等于 `1.2.3`，小于 `2.0.0` |
| `"~1.2.3"` | 大于等于 `1.2.3`，小于 `1.3.0` |

[版本约束文档](https://docs.espressif.com/projects/idf-component-manager/en/latest/reference/versioning.html)

## 6. 普通组件的名字默认取目录名

比如自己写了一个串口组件，目录可以这样放：

```text
components/
└── my_uart/
    ├── CMakeLists.txt
    ├── uart.c
    └── include/
        └── my_uart.h
```

这个组件自己的 `CMakeLists.txt` 可以这么写：

```cmake
idf_component_register(
    SRCS "uart.c"
    INCLUDE_DIRS "include"
)
```

这里调用的是 **ESP-IDF 构建系统的组件注册接口**。看到，注册时不用写组件名，构建系统已经从目录名知道它叫 `my_uart`。`SRCS` 写要编的源文件，`INCLUDE_DIRS` 写公开的头文件目录。别的组件要用它时，才需要写 `REQUIRES my_uart`。
## 7. 同一行 `REQUIRES` 可以引用不同地方的组件

ST7735 例子的 `main/CMakeLists.txt` 里有这么一行：

```cmake
REQUIRES waveshare__esp_lcd_st7735 esp_psram spi_flash
```

| 组件 | 源码位置 |
| --- | --- |
| `waveshare__esp_lcd_st7735` | 项目的 `managed_components/` |
| `esp_psram` | `$IDF_PATH/components/esp_psram/` |
| `spi_flash` | `$IDF_PATH/components/spi_flash/` |

ESP-IDF 直接用各自目录里的源码编译，产物放进当前工程的 `build/`。

还有一类**公共组件**，ESP-IDF 会自动给每个组件加上依赖，比如 `log` 和 `freertos`。所以自己写的 `my_uart` 里想用 `ESP_LOGI()`，直接 `#include "esp_log.h"` 就可以，省掉 `REQUIRES log`。

## 8. 默认编译所有发现的组件，也可以开最小构建

传统 ESP-IDF 构建默认会编译发现的所有组件，哪怕应用只用到其中一部分。第一次构建要从头编，所以通常比较慢。

如果只想编译 `main` 用到的组件，就在根目录的 `CMakeLists.txt` 里，`include(...)` 之后、`project(...)` 之前加一行：

```cmake
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
idf_build_set_property(MINIMAL_BUILD ON)
project(esp32s3_tft_test)
```

放在 `include(...)` 后面，是因为加载完 ESP-IDF 的构建脚本，才能调用 `idf_build_set_property()`。放在 `project(...)` 前面，是因为执行 `project()` 时就会确定哪些组件参与构建，得先把最小构建开关设好。

开启后，ESP-IDF 会从 `main` 顺着依赖一层层找，只编译这些组件和公共基础组件。[ESP-IDF 构建系统文档](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/build-system.html)

## 9. 按改动选 `build`、`reconfigure` 或 `fullclean`

CMake 先根据组件、依赖和源文件生成 `build.ninja`，Ninja 再按规则编译和链接。选哪个命令，要看现有规则能不能继续用，以及要不要把整个构建目录清掉。

| 情况 | 怎么做 |
| --- | --- |
| 改了已有的 `.c` 或 `.h` | `idf.py build`，按需重新编译。 |
| 改了已有 `CMakeLists.txt` 的 `SRCS`、`REQUIRES`，或者改了已有清单的版本约束 | `idf.py build`，跟踪到配置修改时会自动重新跑 CMake。 |
| 手动新增 `idf_component.yml`、移动了组件目录，或者用 `SRC_DIRS` 扫描时新加的 `.c` 没被编进去 | `idf.py reconfigure`，强制重新跑 CMake，再 `idf.py build`。 |
| 换了 SDK 或工具链，旧的 CMake 缓存仍指向原来的环境，或者重新配置后仍引用旧路径 | `idf.py fullclean`，再 `idf.py build`，从头配置和编译。 |

`fullclean` 会清空构建目录里的 CMake 缓存和编译产物。工程根目录的 `sdkconfig` 会保留。[idf.py 命令文档](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/tools/idf-py.html)
