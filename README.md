这是我学习SQL数据分析的实战项目，进行了二次优化与注释。

## 项目说明
本项目 Fork 自 DataWithBaraa/sql-data-analytics-project
在原项目基础上我做了以下个人优化：
- 为部分 SQL 文件添加了中文注释
- 在 12/13 文件中新增了客户/产品段分析查询
- 基于数据结果制作了 Power BI 可视化报告
- 对数据结果进行了业务解读和战略建议

# sql-data-analytics-project
A comprehensive collection of SQL scripts for data exploration, analytics, and reporting. These scripts cover various analyses such as database exploration, measures and metrics, time-based trends, cumulative analytics, segmentation, and more.
This repository contains SQL queries designed to help data analysts and BI professionals quickly explore, segment, and analyze data within a relational database. Each script focuses on a specific analytical theme and demonstrates best practices for SQL queries.

补充的内容

1.report_customers 添加不同客户等级的年龄结构

2.report customers 添加饼图分析
![report customers饼图](images/customers_analytics.png)

3.report products 添加饼图分析
![report products饼图](images/products.png)


结果解读：
核心客户是 40岁以上的中老年群体，大量客户只购买一次（新客户占近八成），客户留存和复购是最大的业务挑战。
产品方面 Mountain-200 系列撑起销售主力，值得重点维护。

未来战略：
针对选品:1.清理低绩效产品；2.提升配件和服装的连带销售，购买自行车时推荐搭配骑行服与头盔
针对客户:1.开拓年轻客户，0个30岁以下客户，利用小红书、抖音等新媒体营销


# SQL Data Analytics Project

> Forked from [DataWithBaraa/sql-data-analytics-project](https://github.com/DataWithBaraa/sql-data-analytics-project). I worked through this course project as SQL practice and then extended it with my own analysis. The original scripts belong to the original author; my additions are listed below.

## Overview

A collection of SQL scripts for exploratory data analysis and reporting on a retail sales dataset (bikes, accessories and clothing). The scripts cover database exploration, measures and metrics, changes over time, cumulative analysis, performance analysis, data segmentation and part-to-whole analysis.

## My contributions

- Added Chinese comments to selected SQL scripts.
- Extended the customer and product reports (scripts 12 and 13) with new customer and product segment queries.
- Added the age structure of each customer tier to the customer report, with a pie chart.
- Added a pie chart analysis to the product report.
- Built a Power BI report from the query results.
- Interpreted the results and wrote business recommendations.

## Key findings

- Core customers are aged 40 and over, and there are no customers under 30.
- Nearly 80% of customers are new, one-time buyers, so retention and repeat purchases are the main business challenge.
- The Mountain-200 series is the main sales driver.

## Recommendations

- **Products:** remove low-performing products, and increase cross-selling of accessories and clothing, for example by suggesting cycling clothing and a helmet when a customer buys a bike.
- **Customers:** reach younger customers through social media platforms such as Xiaohongshu and Douyin.
