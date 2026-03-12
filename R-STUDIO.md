# Create the data frame 


```
root <- data.frame(
  treatment = c("1", "2", "3", "4","5"),
rooting_rate = c(21,20)
leaf_rate = c(1,2,1)
```
```
library(agricolae)
library(tidyr)
library(knitr)
library(kableExtra, warn.conflicts = F, quietly = T)
library(dplyr, warn.conflicts = F, quietly = T)
library(ggplot2)
```

```
options(contrasts=c("contr.sum", "contr.poly")) # zero-sum constraint
```
```
setwd("/Users/ugawoody/Desktop")
getwd()
sydney1<-read.csv("sydney.csv")
data("sydney1")
head(sydney,16)
```

```
sydney$treatment <- as.factor(sydney$treatment)
sydney$replication <- as.factor(sydney$replication)
sydney$plant_material <- as.factor(sydney$plant_material)
```

```
str(sydney)
```

```
library(Rmisc)
```

```
se1 <- summarySE(sydney1, measurevar="Rooting_rate", groupvars=c("treatment"))
se2 <- summarySE(sydney1, measurevar="Leaf_rate", groupvars=c("treatment"))
```

```
aov_rr <- aov(root_rate ~ treatment*plant_material+ replication, data = sydney)
summary(aov_rr)
```
```
aov_rr1 <- aov(root_rate ~ treatment+ plant_material+ replication, data = sydney)
summary(aov_rr1)
```


```
aov_lr <- aov(leaf_rate ~ treatment * plant_material+ replication, data = sydney)
summary(aov_lr)

aov_lr1 <- aov(leaf_rate ~ treatment+ plant_material+ replication, data = sydney)
summary(aov_lr1)
```
```
library(agricolae)
```
```
rooting_r_lsd=LSD.test(aov_rr, "treatment",p.adj = "none"
```
```
leaf_r_lsd=LSD.test(aov_lr, "treatment",p.adj = "none"
```
