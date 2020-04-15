ggplot2使用过程中的常用资源：
 - Cheet sheet at: https://rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf
 - 搜索引擎

## 散点图scatter plot

```
library(ggplot2)
rm(list = ls())
base_size = 14
head(ibs)
      SampleName SV_based_IBS SNP_based_IBS    SV   DEL   INS
    1 77                0.150         0.204 50828 33894 16934
    2 411               0.136         0.215 46638 31123 15515
    3 707               0.159         0.220 54447 36227 18220

p <- ggplot(ibs, aes(x = SNP_based_IBS, y = DEL)) + geom_point() +
   labs(title = "", x = "SNP-based IBS distance", y = "Number of deletions") + 
   theme(axis.title=element_text(size = base_size),
        panel.background = element_blank(), 
        panel.grid.major = element_blank(), 
        panel.grid.minor = element_blank(), 
        panel.border = element_rect(colour = "black", fill=NA,size=1), 
        axis.text.x = element_text(colour="black",size=base_size), 
        axis.text.y = element_text(colour="black",size=base_size), 
        plot.title = element_text(size = base_size, hjust = 0.5), 
        plot.margin = margin(0.3, 0.4, 0.3, 0.3, "cm"))
```
![HPC结构示意图](https://github.com/LAILAB-CAU/lab-docs/blob/master/images/%E9%AB%98%E6%80%A7%E8%83%BD%E7%B3%BB%E7%BB%9F%E7%AE%80%E5%9B%BE.png)



## 折线图curve plot

## 箱图box plot

## 密度图density plot

## 柱状图histogram

## Violin plot

## 热图heatmap