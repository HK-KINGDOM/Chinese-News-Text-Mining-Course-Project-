# Chinese News Text Mining with Co-occurrence & PMI

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)

本项目为《自然语言处理与大模型》课程作业，专注于中文新闻文本的挖掘与分析。我们通过混合爬虫技术从**新浪财经**与**网易新闻**批量获取新闻文本，构建了一个高质量的对比语料库，并系统性地实现了汉字邻近同现概率、点式互信息（PMI）及文档间互信息的计算与可视化分析。

## 项目特点

- **全流程覆盖**：从数据采集、清洗、统计分析到结果可视化的完整NLP项目流程。
- **双源对比**：基于新浪新闻与网易新闻的对比语料库，进行深入的对比分析。
- **多维度分析**：涵盖字符级（邻近同现）、词汇级（PMI）和文档级（互信息）的文本分析。
- **完整可视化**：提供词云、热力图、分布图等多种可视化结果。

## 项目结构

```bash
.
├── 01_数据采集/
│   ├── Crawl_xinlang_data.ipynb    # 新浪新闻爬虫
│   └── Crawl_wangyi_data.ipynb     # 网易新闻爬虫
├── 02_数据分析/
│   ├── xinlang_data_analysis.ipynb      # 新浪数据分析
│   └── wangyi_data_analysis.ipynb       # 网易数据分析
├── 03_核心计算/
│   ├── visual_corpus_prob_analysis.ipynb     # 邻近同现概率计算
│   └── visual_pmi_analysis.ipynb             # 点式互信息计算
├── 04_可视化/
│   ├── Word_frequency_analysis_visualization.ipynb    # 词频分析可视化
│   └── articles_avg_pmi_visual_analysis.ipynb         # 文档互信息可视化
├── data/                              # 数据目录（需自行创建）
│   ├── raw/                          # 原始数据
│   └── cleaned/                      # 清洗后数据
├── requirements.txt                   # 项目依赖
└── README.md                         # 项目说明
```
## 环境要求
Python 版本
Python 3.8 或更高版本
## 基础数据处理
pip install pandas numpy

# 网络爬虫
pip install requests beautifulsoup4 selenium

# 中文分词
pip install jieba

# 数据可视化
pip install matplotlib seaborn wordcloud

# Jupyter 环境
pip install jupyter notebook

## 浏览器驱动（用于Selenium）
项目使用Selenium进行动态页面爬取，需要安装Chrome浏览器和对应的ChromeDriver：

确保已安装 Google Chrome

下载对应版本的 ChromeDriver

将ChromeDriver所在目录添加到系统PATH环境变量中

# 使用说明
## 运行顺序
建议按以下顺序执行代码文件，以确保数据流的完整性：
### 首先执行数据采集
01_数据采集/Crawl_xinlang_data.ipynb
01_数据采集/Crawl_wangyi_data.ipynb
### 然后进行数据清洗和分析
02_数据分析/xinlang_data_analysis.ipynb
02_数据分析/wangyi_data_analysis.ipynb
### 进行核心算法计算
03_核心计算/visual_corpus_prob_analysis.ipynb    # 邻近同现概率
03_核心计算/visual_pmi_analysis.ipynb            # 点式互信息
### 最后生成可视化结果
04_可视化/Word_frequency_analysis_visualization.ipynb    # 词频可视化
04_可视化/articles_avg_pmi_visual_analysis.ipynb         # 文档互信息可视化
**快速开始**
git clone https://github.com/your-username/Chinese-News-Text-Mining.git
cd Chinese-News-Text-Mining

mkdir -p data/raw data/cleaned

jupyter notebook
