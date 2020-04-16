ggplot2使用过程中的常用资源：
 - Cheet sheet at: https://rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf
 - 示例：http://r-statistics.co/Top50-Ggplot2-Visualizations-MasterList-R-Code.html#Jitter%20Plot
 - 搜索引擎

画图基本公式如下：

<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/basic_formula.PNG" width="400">

## 散点图scatter plot

```
library(ggplot2)
rm(list = ls())
data(mpg)  # load mpg dataset
head(mpg)
  manufacturer model displ  year   cyl trans      drv     cty   hwy fl    class  
1 audi         a4      1.8  1999     4 auto(l5)   f        18    29 p     compact
2 audi         a4      1.8  1999     4 manual(m5) f        21    29 p     compact
3 audi         a4      2    2008     4 manual(m6) f        20    31 p     compact

base_size = 14

p <- ggplot(mpg, aes(x = cty, y = hwy)) + geom_point() +
   labs(title = "", x = "cty", y = "hwy") + 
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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/scatter_plot.jpg" width="300">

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

p <- p + geom_text(x=25,y=15,
                   label=lm_eqn(mpg, "cty", "hwy"),
                   color='blue',parse=T) +
  geom_smooth(method='lm') 
p
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/scatter_plot_add_regression.jpg" width="300">

## 折线图curve plot

折线图中只有一个group，x轴为连续变量。
```
fig <- ggplot(mtcars, aes(mpg,qsec)) + 
  geom_line() + 
  geom_point() + 
  labs(title="", x=expression(paste("mpg (x", 10^{9}, ")")), y =expression(paste("qsec (x", 10^{9}, ")")))

fig = fig +theme(panel.border = element_rect( fill = NA, colour = "black", size = 1), 
                 panel.grid.major = element_blank(),
                 panel.grid.minor = element_blank(), 
                 panel.background = element_blank())
fig
```
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/curve_plot.jpg" height="300">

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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/sequenced_bases_multiple_group.jpg" height="300">


## 箱图box plot
```
fig <- ggplot(mpg, aes(x=class, y=cty, color=class)) + 
  scale_color_manual(values=c("#E41A1C", "#377EB8", "#4DAF4A", "#984EA3", "#FF7F00", "#FFFF33", "#A65628")) +
  geom_boxplot() +
  labs(title="",x="class", y = "cty")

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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/box_plot.jpg" width="300">

## Violin plot
```
fig <- ggplot(mpg, aes(x=class, y=cty, color=class)) + 
  scale_color_manual(values=c("#E41A1C", "#377EB8", "#4DAF4A", "#984EA3", "#FF7F00", "#FFFF33", "#A65628")) +
  geom_violin(trim=FALSE, fill="white") + 
  geom_boxplot(width=0.1) +
  labs(title="",x="class", y = "cty")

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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/violin_plot.jpg" width="300">

## 密度图density plot

多个groups的密度图
```
fig <- ggplot(mpg, aes(cty, color=factor(cyl))) + 
  geom_density(aes(y = ..density..)) + 
  ylab("Density") + 
  xlab("cty") + 
  ggtitle("City Mileage Grouped by Number of cylinders") +
  theme(plot.title = element_text(hjust = 0.5), 
      legend.position = c(0.7,0.75), 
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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/density_plot.jpg" width="300">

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
<img src="https://github.com/LAILAB-CAU/lab-docs/blob/master/images/rstudio_demo/histogram.jpg" width="300">

## 柱状图bar plot

保证例子中是有显示显著水平的

## 韦恩图venn diagram


## 热图heatmap

