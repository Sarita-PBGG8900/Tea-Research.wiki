# Create the data frame 


```
root <- data.frame(
  treatment = c("1", "2", "3", "4","5"),
rooting_rate = c(21,20)
leaf_rate = c(1,2,1)
```
```
root$treatment <- as.factor(root$treatment)
```
```
library(Rmisc)
```
```
(se1 <- summarySE(root, measurevar="Rooting_Quality", groupvars=c("treatment")))
```
```
aov_rr <- aov(rooting_rate ~ treatment, data = root)
summary(aov_rr)
```
```
aov_lr <- aov(leaf_rate ~ treatment, data = root)
summary(aov_lr)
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
