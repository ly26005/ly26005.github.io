{{- $dir := printf "/%s" (.File.Dir | replaceRE "\\\\" "/") -}}
{{- $cat := "生活" -}}
{{- if strings.Contains $dir "/comm/" }}{{- $cat = "通信" -}}
{{- else if strings.Contains $dir "/chip/" }}{{- $cat = "芯片" -}}
{{- else if strings.Contains $dir "/ai/" }}{{- $cat = "AI" -}}
{{- else if strings.Contains $dir "/history/" }}{{- $cat = "历史" -}}
{{- else if strings.Contains $dir "/life/" }}{{- $cat = "生活" -}}
{{- else if strings.Contains $dir "/literature/" }}{{- $cat = "文学" -}}
{{- end -}}
---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
draft: false # 设为 true 时为草稿，不会发布到线上
categories: ["{{ $cat }}"] # 可选：通信 / 芯片 / AI / 历史 / 生活 / 文学
tags: []
summary: ""
---

## 正文标题

在这里开始写作。
