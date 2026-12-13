---
title: QMK Setup
description: Set up the QMK CLI and repositories
date: 2026-12-12
tags:
  - keyboard
  - qmk
draft: false
---

I often find myself referring to the [QMK docs](https://docs.qmk.fm/) to set up the CLI and repositories. This note keeps the commands together for when the `qmk_userspace` repository is already ready to use.

## Clone the required repositories

```bash
git clone git@github.com:AH134/qmk_userspace.git
git clone --recurse-submodules git@github.com:AH134/qmk_firmware.git
cd qmk_firmware
git remote add upstream https://github.com/qmk/qmk_firmware.git
```

## Install the QMK CLI

```bash
curl -fsSL https://install.qmk.fm | sh
```

## Configure the QMK CLI

```bash
qmk setup -H /path/to/qmk_firmware

qmk config user.keyboard=keebio/iris/rev8
qmk config user.keymap=ah134
```

This could be a shell script, but it is useful to keep the steps in a note.
