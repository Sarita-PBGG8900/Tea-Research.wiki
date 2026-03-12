# Create the data frame 
```
root <- data.frame(
  treatment = c("CK"),
rooting_p = c(21,20)
rooting_q = c(1,2,1)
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
aov_rq <- aov(Rooting_Quality ~ treatment, data = root)
summary(aov_rq)
```
```
library(agricolae)
```
```
(rooting_p_lsd=LSD.test(aov_rp, "treatment",p.adj = "none"))

```