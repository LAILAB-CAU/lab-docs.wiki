ggplot2使用过程中的常用资源：
 - Cheet sheet at: https://rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf
 - 搜索引擎

画图基本公式如下：

<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/basic_formula.PNG" width="500">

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
p
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/IBS_distance_vs_DEL_count.jpg" width="250">

添加回归线，看x轴变量和y变量的相关性及显著性。
```
lm_eqn <- function(df, y, x){
    formula = as.formula(sprintf('%s ~ %s', y, x))
    m <- lm(formula, data=df);
    eq <- substitute(~~italic(R)^2~"="~r2*","~~italic(p_value)~"="~pvalue, 
     list(r2 = format(summary(m)$r.squared, digits = 3),
         pvalue = format(summary(m)$coefficients[2,'Pr(>|t|)'], digits=1)))
    as.character(as.expression(eq));                 
}

p <- p + geom_text(x=0.15,y=3000,
                   label=lm_eqn(ibs, "DEL", "SNP_based_IBS"),
                   color='blue',parse=T) +
  geom_smooth(method='lm') 
p
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/IBS_distance_vs_DEL_count_add_regression.jpg" width="250">

## 折线图curve plot

折线图中只有一个group，x轴为连续变量。
```
head(sub_df)
  sampleID Total_Bases Pass_Bases Corrected_Bases
1 B073            77.8       56.6            70.3
2 C002            76.4       60.1            70.7
3 C003            82.0       60.5            70.8

fig <- ggplot(sub_df, aes(Pass_Bases,Corrected_Bases)) + 
  geom_line() + 
  geom_point() + 
  labs(title="", x=expression(paste("Pass bases (x", 10^{9}, ")")), y =expression(paste("Corrected bases (x", 10^{9}, ")")))

fig = fig +theme(panel.border = element_rect( fill = NA, colour = "black", size = 1), 
                 panel.grid.major = element_blank(),
                 panel.grid.minor = element_blank(), 
                 panel.background = element_blank())
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/sequenced_bases.jpg" height="200">

折线图中有多个groups，且x轴为不连续的变量。
```
head(y)
  sampleName    variable    value sampleName_new
1        B73 Total_Bases 77.81782            B73
2       E600 Total_Bases 76.40795           E600
3       D619 Total_Bases 82.04591           D619

fig <-  ggplot(y, aes(x=sampleName_new, y=value, group=variable, colour=variable)) + 
  geom_line(size = 0.5) + 
  geom_point(aes(shape=variable),size = 1) + 
  labs(title="", x="", y =expression(paste("Base count (x", 10^{9}, ")"))) +
  geom_hline(yintercept=70, linetype="dashed", color = "black")

fig = fig +theme(legend.position = c(0.75,0.85),
                 panel.border = element_rect( fill = NA, colour = "black", size = 1),
                 panel.grid.major = element_blank(),
                 panel.grid.minor = element_blank(), 
                 panel.background = element_blank(), 
                 legend.title = element_blank(),
                 legend.text=element_text(size=base_size),
                 legend.key = element_blank(), 
                 legend.direction = "horizontal", 
                 axis.text.x = element_text(angle = 90,size=10, hjust = 0.3, vjust=0.5, colour = "black") ,
                 axis.text.y = element_text(size=base_size, colour = "black"),
                 plot.margin = margin(-0.5, 0, -0.4, 0, "cm"),                 
                 axis.title=element_text(size=base_size)) 
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/sequenced_bases_multiple_group.jpg" height="200">


## 箱图box plot
```
head(y)
  variable  value
1 Deletion 25.301
2 Deletion 29.800
3 Deletion 20.450

fig <- ggplot(y, aes(x=variable, y=value, color=variable)) + 
  scale_color_manual(values=c("#E69F00", "#56B4E9")) +
  geom_boxplot(width=0.1) +
  labs(title="",x="SV type", y = expression(paste("Number of SVs (x", 10^{3}, ")")))

fig <- fig + theme(axis.line = element_line(colour = "black",size=1),
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(), 
        panel.background = element_blank(), 
        legend.position = "none",
        axis.text.x = element_text(size=base_size,colour = "black"),  
        axis.text.y = element_text(size=base_size, colour = "black"),
        axis.title=element_text(size=base_size))
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/DEL_INS_count_boxplot.jpg" width="250">

## Violin plot
```
head(y)
  variable  value
1 Deletion 25.301
2 Deletion 29.800
3 Deletion 20.450

fig <- ggplot(y, aes(x=variable, y=value, color=variable)) + 
  scale_color_manual(values=c("#E69F00", "#56B4E9")) +
  geom_violin(trim=FALSE, fill="white") + 
  geom_boxplot(width=0.1) +
  labs(title="",x="SV type", y = expression(paste("Number of SVs (x", 10^{3}, ")")))

fig <- fig + theme(axis.line = element_line(colour = "black",size=1),
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(), 
        panel.background = element_blank(), 
        legend.position = "none",
        axis.text.x = element_text(size=base_size,colour = "black"),  
        axis.text.y = element_text(size=base_size, colour = "black"),
        axis.title=element_text(size=base_size))
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/DEL_INS_count_violin.jpg" width="250">

## 密度图density plot

多个groups的密度图
```
head(df)
   identity    type
1 0.8878083 HAC_raw
2 0.8330756 HAC_raw
3 0.8005785 HAC_raw

fig <- ggplot(df, aes(identity, color=type)) + 
  geom_density(aes(y = ..density..)) + 
  ylab("Density") + 
  xlab("Identity") + 
  ggtitle("Mo17") +
  xlim(0.7,1) +
  theme(plot.title = element_text(hjust = 0.5), 
      legend.position = c(0.3,0.75), 
      legend.title = element_blank(),
      legend.key.width = unit(0.2, "cm"),
      legend.text=element_text(size=base_size),
      axis.title=element_text(size = base_size),
      panel.background = element_blank(), 
      panel.grid.major = element_blank(), 
      panel.grid.minor = element_blank(), 
      panel.border = element_rect(colour = "black", fill=NA,size=1), 
      axis.text.x = element_text(size=base_size), 
      axis.text.y = element_text(colour="black", size=base_size))
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/hac_vs_fast_mode.jpg" width="250">

多个groups的直方图
```
head(df)
   identity    type
1 0.8878083 HAC_raw
2 0.8330756 HAC_raw
3 0.8005785 HAC_raw

fig <- ggplot(df, aes(identity, fill=type)) + 
  geom_histogram(binwidth = 0.05,aes(y=0.05*..density..), position = 'dodge') + 
    # 这里0.05*..density.. 是因为binwidth=0.05,保证y轴的值对应每个group的proportion,是0和1间的数。
  ylab("Proportion") + 
  xlab("Identity") + 
  ggtitle("Mo17") +
  xlim(0.7,1) +
  theme(plot.title = element_text(hjust = 0.5), 
      legend.position = c(0.3,0.75), 
      legend.title = element_blank(),
      legend.key.width = unit(0.2, "cm"),
      legend.text=element_text(size=base_size),
      axis.title=element_text(size = base_size),
      panel.background = element_blank(), 
      panel.grid.major = element_blank(), 
      panel.grid.minor = element_blank(), 
      axis.line = element_line(colour = "black",size=1),
      axis.text.x = element_text(size=base_size), 
      axis.text.y = element_text(colour="black", size=base_size))
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/hac_vs_fast_mode_histogram.jpg" width="250">

## 柱状图bar plot

保证例子中是有显示显著水平的

## 韦恩图venn diagram


## 热图heatmap

