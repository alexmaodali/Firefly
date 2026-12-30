---
title: emacs-learn
published: 2026-12-30
pinned: false
description: emacs-learn
tags: [other]
image: 'api'
category: other
slug: emacs-learn
draft: false
---

## 打开交互教程文档

- C-h t
- 其他windows翻页 ESC + C-v

## 方向移动

M的其他按法 可以先短按ESC 然后再次按下其他键位 或者直接按下Alt

- 上 C-p
- 下 C-n
- 左/后退back C-b
- 右/前进forward C-f
- 行首与行尾 C-a C-e

- 对应vim的gg G -> M-< M->

- M-ae 段首段尾
- M-fb 单词前进后退

## 文本搜索

- C-s 向下搜索 跳转到下一个匹配 C-s
- C-r 向上搜索
- 如果想退回到搜索前的位置 C-g
- 如果想停留当前的搜索位置 Enter

## Emacs 文件操作

- 保存文件 C-x C-s
- 打开文件 C-x f     新窗口打开文件 C-x 4 f
- 打开buffer C-x b  单独窗口打开buffer列表 C-x C-b


## Window 操作

- 上下分割 C-x 2
- 左右分割 C-x 3
- 关闭当前 C-x 0
- 只保留当前 C-x 1
- 切换到下一个 C-x o


## 目录操作

Dired是Emacs自带的文件管理器

启动： C-x C-f

打开当前文件所在目录 C-x C-j 打开后可以输入h打开help doc

## Info操作

- n p ] [ 翻页
- i indexs
- m menus
- tab jump to menus
- S-Tab
- l means last

## 多次操作

C-u 1-9 commands

- C-u 8 C-n

## Delte Action

<DEL>    Delete the character just before the cursor
C-d   	 Delete the next character after the cursor

M-<DEL>  Kill the word immediately before the cursor
M-d	     Kill the next word after the cursor

C-k	     Kill from the cursor position to end of line
M-k	     Kill to the end of the current sentence

## Yank & Cut

- yank: C-y M-y
- cut: C-W

## Recursive Editing Level

- ESC ESC ESC to quit

## Help

- C-h c C-p: short desc of command
- C-h k C-p: doc for command
- C-h x

## Exit

- C-x C-c