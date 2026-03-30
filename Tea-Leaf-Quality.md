### Codes used for tea quality 03/30/2026
###### I made a few edits, so always refer to the original files. Also, I reduced the thickness of Yunnan as the leaves are very mature.

```
leaf_quality_ten <- read_excel("Desktop/leaf_quality_ten.xlsx", 
sheet = "lxw")
```
```
leaf_quality_ten$clone=as.factor(leaf_quality_ten$clone)
```
```
leaf_quality_l<- aov(length_cm ~ clone , data = leaf_quality_ten)
summary(leaf_quality_l) 
```
```
(leaf_l=LSD.test(leaf_quality_l, "clone", p.adj = "none"))
```
```
leaf_quality_w<- aov(width_cm ~ clone , data = leaf_quality_ten)
summary(leaf_quality_w) 
```
```
(leaf_w=LSD.test(leaf_quality_w, "clone", p.adj = "none"))
```
```
leaf_quality_ten <- read_excel("Desktop/leaf_quality_ten.xlsx",   sheet = "bud_l")
```
```
leaf_quality_bud_l<- aov(bud_l_cm ~ clone , data = leaf_quality_ten)
summary(leaf_quality_bud_l)
```
```
(bud_l=LSD.test(leaf_quality_bud_l, "clone", p.adj = "none"))
```
```
leaf_quality_ten <- read_excel("Desktop/leaf_quality_ten.xlsx",   sheet = "weight")
```

```
leaf_dry_w<- aov(dry_wt_gm ~ clone+replication , data = leaf_quality_ten)
summary(leaf_dry_w)
```
```
(dry_w=LSD.test(leaf_dry_w, "clone", p.adj = "none"))
```
```
fresh_wt<- aov(fresh_wt_gm ~ clone+replication , data = leaf_quality_ten)
summary(fresh_wt)
```
```
(fresh_w=LSD.test(fresh_wt, "clone", p.adj = "none"))
``` 

```
leaf_quality_ten <- read_excel("Desktop/leaf_quality_ten.xlsx",   sheet = "thick")
```

```
leaf_thick<- aov(leaf_thickness_mm ~ clone, data = leaf_quality_ten)
summary(leaf_thick) 
```
```
leaf_thick_mean=LSD.test(leaf_thick, "clone", p.adj = "none"))
```
```
leaf_quality_ten <- read_excel("Desktop/leaf_quality_ten.xlsx",   sheet = "chl")
```
```
chlorophyll<- aov(relative_chlorophyll ~ clone, data = leaf_quality_ten)
summary(chlorophyll)
```
```
(leaf_chlorophyll=LSD.test(chlorophyll, "clone", p.adj = "none"))
```









