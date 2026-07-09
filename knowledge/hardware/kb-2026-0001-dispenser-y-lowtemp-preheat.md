---
id: "kb-2026-0001"
title: "分注ロボット Y — 低温環境(-5℃)での Y 軸脱調は電源投入前 30 分プリヒートで解消"
type: "procedure"
domain: "hardware"
tags:
  - "dispenser-robot"
  - "low-temperature"
  - "step-loss"
  - "preheat"
  - "grease"
sources:
  - kind: "discord"
    url: "https://discord.com/channels/1496410187119202334/1496410187802742827/1524610314728116295"
people:
  - "unassigned"
confidence: "high"
status: "active"
created: "2026-07-09"
last_verified: "2026-07-09"
owner: "unassigned"
---

## 概要
## 事象

分注ロボット Y は低温環境（-5℃）で Y 軸が脱調する。

## 原因

グリスの粘度が低温で上昇し、トルク不足が発生する。

## 対処手順

電源投入前に **30 分プリヒート**する。これによりグリス粘度が下がってトルクが回復し、脱調が解消する。

- -5℃ の環境で追試を実施し、30 分プリヒートでトルク確保・脱調ゼロを確認済み。

## 運用

低温出荷時はプリヒート 30 分を**標準手順**とする。
