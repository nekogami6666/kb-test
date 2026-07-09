---
id: "kb-2026-0001"
title: "分注ロボット Y の低温脱調はプリヒート30分で解消（原因：グリス粘度上昇）"
type: "procedure"
domain: "hardware"
tags:
  - "dispenser-robot"
  - "low-temperature"
  - "step-loss"
  - "preheat"
  - "grease-viscosity"
sources:
  - kind: "discord"
    url: "https://discord.com/channels/1496410187119202334/1496410187802742827/1524610681851347084"
people:
  - "unassigned"
confidence: "high"
status: "active"
created: "2026-07-09"
last_verified: "2026-07-09"
owner: "unassigned"
---

## 概要
分注ロボット Y が低温環境（-5℃）で Y 軸脱調を起こす問題の原因と対処手順。

## 原因

低温によりグリスの粘度が上昇し、Y 軸のトルクが不足して脱調が発生する。

## 対処手順

電源投入前に **30分間プリヒート**を行う。  
-5℃ 環境での検証で、プリヒート後はトルクが十分回復し脱調がゼロになることが確認されている。

## 適用範囲

低温環境での出荷・運用時には、プリヒートを標準手順として実施する。
