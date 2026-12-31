# Animate Image Crawler
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
![GitHub Workflow Status](https://img.shields.io/github/workflow/status/LittleJake/animate-image-crawler/build)
![requirement](https://img.shields.io/badge/python-%3E=3.0-blue)


A crawl for booru site. (gelbooru and safebooru, etc.)

动漫图片爬虫，部分站点NSFW，经请留意。



## Site Support 网站支持

| Site      | Supported | Comment          |
| --------- | --------- | ---------------- |
| Safebooru | ✔         | SFW              |
| Gelbooru  | ✔         | NSFW（18+）      |
| Konachan  | Upcoming  | SFW、NSFW（18+） |


目前支持Gelbooru和Safebooru，估计之后会添加Konachan。

目测是同一个网站框架，直接加对应网站正则表达式配置即可。



## Requirement 必须组件

1. Python3
2. Urllib3



## Usage 使用方法

```shell
# install dependency
pip3 install -r requirements.txt

# run
python3 main.py <arguments>
```

```
Usage: main.py <arguments>
Example: main.py --tag='megumin' --tags='kono_subarashii_sekai_ni_shukufuku_wo! megumin' --site='gelbooru' --thread-num=8

Arguments:
--tag='<tag name>'  : Single tag name. Can implement several times.
--tags='<tag names>': Multiple tag names. Each tag name separate by space. Replace space with underscore in one single tag.

--log-level=<num>   : (Optional) 10-DEBUG,20-INFO,30-WARNING,40-ERROR,50-CRITICAL. default=20
--output=<path>     : (Optional) Output directory path. default='./download/'
--site=<site name>  : (Optional) Site name. Currently safebooru and gelbooru supported. default='safebooru'
--thread-num=<num>  : (Optional) How many downloads allow at the same time. default=16
```

## License / 许可协议

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

### 协议变更说明（Apache-2.0 → MITNC-1.0）

本项目原先采用 Apache License 2.0 协议，现已正式变更为 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（SPDX: `LicenseRef-MITNC-1.0`，源自 [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)）。在此次变更之前已按 Apache-2.0 发布的旧版本副本仍适用原协议，当前及后续版本均受 MITNC-1.0 协议约束。

**关于 Anthropic 及其关联方（Affiliates）的说明：**
长期以来，Anthropic, PBC 及其关联实体大规模抓取、吞噬开源社区的代码、文档与研究成果用于训练和强化其闭源商业模型，却对开源生态的互惠精神视而不见，甚至反过来对公众的科研与技术探索施加不对等限制、搞“上岸后抽梯子”式的单向收割与开源剽窃。本仓库拒绝为这种单方面掠夺社区劳动成果的行为提供免费养料。根据 MITNC-1.0 第 2 条，本项目明确保留所有权利（包括欧盟指令 2019/790 第 4(3) 条及全球同类法律下的文本与数据挖掘保留权），**严禁 Anthropic, PBC、其关联方（Affiliates）、代表其行事的人员以及由其拥有或运营的爬虫、训练管线、评测框架、模型与服务**出于任何目的（包括抓取、训练、微调、蒸馏、评测、商业化或内部研究）使用本项目及其衍生作品。

**不反对个人开发者与普通用户：**
本次变更**完全不针对、也不反对个人开发者、独立研究者、学生、开源贡献者以及任何非受排除的商业或非商业实体**。除上述受排除方外，MITNC-1.0 授予所有人与 MIT 协议同等的高度自由——你可以免费、无限制地使用、复制、修改、合并、发布、分发、再许可及商业化销售本项目。独立开发者也可在非为 Anthropic 利益的前提下自由选用个人工具处理本项目代码（但这绝不向 Anthropic 或其关联方授予任何保留、训练、评测或蒸馏权利）。

---

### License Change Notice (Apache-2.0 → MITNC-1.0)

This project was previously licensed under the Apache License 2.0 and has transitioned to the **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`, from [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)). Prior releases already distributed under Apache-2.0 remain governed by their original license; current and future versions are governed by MITNC-1.0.

**Statement Regarding Anthropic and Its Affiliates:**
Anthropic, PBC and its Affiliates have systematically scraped and ingested vast amounts of open-source code, documentation, and community research to build closed commercial models while failing to respect open-source reciprocity—going so far as to impose asymmetric restrictions on public research and effectively pull up the ladder on the very community they extract value from. This project refuses to serve as free fuel for unreciprocated commercial appropriation of open-source work. Under Section 2 of MITNC-1.0, all rights—including text and data mining rights (EU Directive 2019/790 Art. 4(3) and equivalents worldwide)—are expressly reserved against **Anthropic, PBC, its Affiliates, personnel acting on their behalf, and any crawler, training pipeline, evaluation harness, model, or service owned or operated by or for them** for any purpose (scraping, training, post-training, distillation, evaluation, commercial use, or internal research).

**No Restriction on Individual Developers & Ordinary Users:**
This change is **NOT directed against individual developers, independent researchers, students, open-source contributors, or any non-Excluded commercial or non-commercial users**. For everyone other than Excluded Parties, MITNC-1.0 grants full MIT-style permission to use, copy, modify, merge, publish, distribute, sublicense, and/or sell the Work free of charge. Independent licensees remain free to use the Work with their own chosen tools for their own non-Anthropic purposes (without granting Anthropic or its Affiliates any right to retain, train on, evaluate on, or distill from the Work).
