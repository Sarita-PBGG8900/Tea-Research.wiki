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

```
library(ggplot2)
library(emmeans)
library(multcomp)
library(dplyr)

# ── 1. Convert to factor ──────────────────────────────────────────────────────
tea_leaf_analysis$collection_from <- as.factor(tea_leaf_analysis$collection_from)
tea_leaf_analysis$clone_field     <- as.factor(tea_leaf_analysis$clone_field)

# ── Check levels — copy exact names shown here ────────────────────────────────
print(levels(tea_leaf_analysis$collection_from))   # <-- share this output with me

# ── 2. Fit model ──────────────────────────────────────────────────────────────
model <- aov(bud_l_cm ~ clone_field * collection_from, data = tea_leaf_analysis)

# ── 3. Get LSD letters ────────────────────────────────────────────────────────
emm <- emmeans(model, ~ collection_from | clone_field)

cld_result <- multcomp::cld(emm,
                             adjust  = "none",
                             Letters = letters,
                             alpha   = 0.05)

cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)

# ── 4. Label positions ────────────────────────────────────────────────────────
label_pos <- tea_leaf_analysis %>%
  group_by(clone_field, collection_from) %>%
  summarise(label_y = max(bud_l_cm, na.rm = TRUE) + 0.4,
            .groups = "drop")

cld_df <- cld_df %>%
  left_join(label_pos, by = c("clone_field", "collection_from"))

# ── 5. Get exact level names for color mapping ────────────────────────────────
env_levels <- levels(tea_leaf_analysis$collection_from)
print(env_levels)   # e.g. "field" "greenhouse" OR "Field" "Greenhouse"

# ── 6. Assign colors using exact level names ──────────────────────────────────
my_fill_colors  <- setNames(c("#D32F2F", "#00796B"), env_levels)
my_point_colors <- setNames(c("#B71C1C", "#004D40"), env_levels)

print(my_fill_colors)   # verify colors are mapped correctly

# ── 7. Boxplot ────────────────────────────────────────────────────────────────
ggplot(tea_leaf_analysis, 
       aes(x    = clone_field, 
           y    = bud_l_cm, 
           fill = collection_from)) +         # fill MUST be inside aes()

  geom_boxplot(position     = position_dodge(width = 0.8),
               width         = 0.6,
               outlier.shape = 21,
               outlier.size  = 2,
               alpha         = 0.85) +

  geom_jitter(aes(color = collection_from),   # color MUST be inside aes()
              position = position_jitterdodge(jitter.width = 0.15,
                                              dodge.width  = 0.8),
              size  = 1.8,
              alpha = 0.5) +

  geom_text(data = cld_df,
            aes(x     = clone_field,
                y     = label_y,
                label = .group,
                group = collection_from),
            position    = position_dodge(0.8),
            size        = 4.5,
            fontface    = "bold",
            inherit.aes = FALSE) +

  # Colors auto-matched to your exact level names
  scale_fill_manual(values = my_fill_colors,
                    name   = "Environment") +  # legend title
  scale_color_manual(values = my_point_colors,
                     name   = "Environment") + # legend title

  labs(
    title    = "Bud Length Comparison Across Tea Genotypes",
    subtitle = "Field vs Greenhouse | Letters indicate LSD significance (p < 0.05)",
    x        = "Genotype",
    y        = "Bud Length (cm)"
  ) +

  theme_bw() +
  theme(
    plot.title         = element_text(hjust = 0.5, face = "bold", size = 14),
    plot.subtitle      = element_text(hjust = 0.5, size = 10, color = "gray40"),
    axis.text.x        = element_text(angle = 45, hjust = 1, size = 11, face = "bold"),
    axis.text.y        = element_text(size = 10),
    axis.title         = element_text(size = 12, face = "bold"),
    legend.position    = "top",              # legend at top
    legend.title       = element_text(face = "bold", size = 11),
    legend.text        = element_text(size = 10),
    legend.key.size    = unit(1, "cm"),      # bigger legend keys
    panel.grid.minor   = element_blank(),
    panel.grid.major.x = element_blank()
  )

# ── 8. Save ───────────────────────────────────────────────────────────────────
ggsave("tea_bud_length_boxplot.png",
       width  = 14,
       height = 7,
       dpi    = 300)
```

##Anova (fifth matured leaf) relative chl content

```
tea_leaf_analysis$clone=as.factor(tea_leaf_analysis$clone) 
tea_leaf_analysis$leaf_stage=as.factor(tea_leaf_analysis$leaf_stage)
```

```
rc_aov<-aov(relative_chl_content ~ clone, data=tea_leaf_analysis)
summary(rc_aov)
```
```
            Df Sum Sq Mean Sq F value Pr(>F)    
clone         9   3095   343.9   21.37 <2e-16 ***
Residuals   102   1642    16.1       
```

## thickness_cm ~ clone

```
     Df  Sum Sq   Mean Sq F value   Pr(>F)    
clone         9 0.01893 0.0021034   7.741 1.31e-08 ***
Residuals   102 0.02772 0.0002717         
```
## thickness_mm ~ clone
```
  Df Sum Sq Mean Sq F value   Pr(>F)    
clone         9  1.893 0.21034   7.741 1.31e-08 ***
Residuals   102  2.772 0.02717  
```
## Mean comparison (relative chl content)
```
(mm_leaf_thick=LSD.test(rc_aov_mm, "clone", p.adj = "none"))
```

```
$groups
           relative_chl_content groups
tetraclone             79.42727      a
assamica               76.05000     ab
yunnan                 74.55000     bc
uga46                  72.39000    bcd
uga19                  71.89000     cd
rosea                  70.99167     de
uga90                  68.13700      e
uga68                  64.60364      f
MSClone                63.88889      f
uga52                  63.33000      f
```


```
$groups
           thickness_mm groups
tetraclone    1.3736364      a
assamica      1.3137500      a
uga46         1.1140000      b
yunnan        1.1075000      b
uga90         1.0330000     bc
uga52         1.0020000     bc
uga19         1.0000000     bc
MSClone       0.9994444     bc
rosea         0.9966667     bc
uga68         0.9672727      c
```
```
$groups
           thickness_cm groups
tetraclone   0.13736364      a
assamica     0.13137500      a
uga46        0.11140000      b
yunnan       0.11075000      b
uga90        0.10330000     bc
uga52        0.10020000     bc
uga19        0.10000000     bc
MSClone      0.09994444     bc
rosea        0.09966667     bc
uga68        0.09672727      c
```
```
leaf_l_aov<-aov(leaf_l_cm ~ clone*leaf_stage, data=tea_leaf_analysis) 
summary(leaf_l_aov)
```
```
                  Df Sum Sq Mean Sq F value   Pr(>F)    
clone              9   83.6     9.3   12.56 2.13e-15 ***
leaf_stage         1  369.1   369.1  498.67  < 2e-16 ***
clone:leaf_stage   9   58.7     6.5    8.81 5.92e-11 ***
Residuals        181  134.0     0.7 
```
```
leaf_w_aov<-aov(leaf_w_cm ~ clone*leaf_stage, data=tea_leaf_analysis) 
summary(leaf_w_aov)
```
```
                  Df Sum Sq Mean Sq F value   Pr(>F)    
clone              9  16.12    1.79  18.744  < 2e-16 ***
leaf_stage         1  77.96   77.96 815.861  < 2e-16 ***
clone:leaf_stage   9   8.53    0.95   9.913 2.63e-12 ***
Residuals        181  17.30    0.10                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
fresh_wt_g_aov<-aov(fresh_wt_g ~ clone*leaf_stage, data=tea_leaf_analysis) 
summary(fresh_wt_g_aov)
```   
```   
            Df Sum Sq Mean Sq F value  Pr(>F)    
clone              9 1.7663  0.1963  33.046 < 2e-16 ***
leaf_stage         1 0.8978  0.8978 151.172 < 2e-16 ***
clone:leaf_stage   9 0.5057  0.0562   9.462 9.3e-12 ***
Residuals        181 1.0749  0.0059                    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
dry_wt_g_aov<-aov(dry_wt_g ~ clone*leaf_stage, data=tea_leaf_analysis) 
summary(dry_wt_g_aov)
```
``` 
                 Df  Sum Sq Mean Sq F value   Pr(>F)    
clone              9 0.10048 0.01116   9.703 4.73e-12 ***
leaf_stage         1 0.09977 0.09977  86.704  < 2e-16 ***
clone:leaf_stage   9 0.07164 0.00796   6.918 1.51e-08 ***
Residuals        181 0.20827 0.00115                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga68'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'yunnan'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga90'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga19'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'MSClone'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga46'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'rosea'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga52'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'tetraclone'))
summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'assamica'))
```
```
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'yunnan'))
            Df Sum Sq Mean Sq F value Pr(>F)
leaf_stage   1  3.112   3.112    2.14  0.159
Residuals   20 29.081   1.454               
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga90'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1 30.859  30.859   111.6 1.27e-08 ***
Residuals   16  4.424   0.276                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga19'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1  36.82   36.82   61.56 1.72e-06 ***
Residuals   14   8.37    0.60                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'MSClone'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1  77.65   77.65   157.6 6.64e-14 ***
Residuals   32  15.77    0.49                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga46'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1 28.916  28.916   61.22 1.13e-06 ***
Residuals   15  7.085   0.472                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'rosea'))
            Df Sum Sq Mean Sq F value  Pr(>F)    
leaf_stage   1  7.938   7.938   35.16 1.3e-05 ***
Residuals   18  4.064   0.226                    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'uga52'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1  90.00   90.00   49.59 2.78e-06 ***
Residuals   16  29.04    1.82                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'tetraclone'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1  79.75   79.75   119.4 1.24e-09 ***
Residuals   19  12.69    0.67                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
> summary(aov(leaf_l_cm~ leaf_stage, data= tea_leaf_analysis,subset = clone == 'assamica'))
            Df Sum Sq Mean Sq F value   Pr(>F)    
leaf_stage   1  56.53   56.53    77.9 1.51e-07 ***
Residuals   16  11.61    0.73                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
library(agricolae)
library(emmeans)
library(multcomp)
library(dplyr)
library(ggplot2)

# 1. Fit model 
leaf_l_aov <- aov(leaf_l_cm ~ clone * leaf_stage, data = tea_leaf_analysis)

# 2. Check means table 
model.tables(leaf_l_aov, type = "means", se = T)

# 3. LSD for clone
lsd_clone <- LSD.test(leaf_l_aov,
                      trt     = "clone",
                      p.adj   = "none",
                      console = TRUE)
lsd_clone$groups

# ── 4. LSD for leaf_stage ─────────────────────────────────────────────────────
lsd_stage <- LSD.test(leaf_l_aov,
                      trt     = "leaf_stage",
                      p.adj   = "none",
                      console = TRUE)
lsd_stage$groups

# ── 5. LSD for interaction (clone x leaf_stage) ───────────────────────────────
lsd_interaction <- LSD.test(leaf_l_aov,
                             trt     = c("clone", "leaf_stage"),
                             p.adj   = "none",
                             console = TRUE)
lsd_interaction$groups

# ── 6. EMmeans — pairwise FML vs YTL within each clone ───────────────────────
emm <- emmeans(leaf_l_aov, ~ leaf_stage | clone)

# Pairwise comparison FML vs YTL per clone
pairs_result <- pairs(emm, adjust = "none")
summary(pairs_result)

# Compact letter display
cld_result <- multcomp::cld(emm,
                             adjust  = "none",
                             Letters = letters,
                             alpha   = 0.05)
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
print(cld_df)

# ── 7. Summary table with means, SD, SE ───────────────────────────────────────
summary_table <- tea_leaf_analysis %>%
  group_by(clone, leaf_stage) %>%
  summarise(
    N    = n(),
    Mean = round(mean(leaf_l_cm, na.rm = TRUE), 3),
    SD   = round(sd(leaf_l_cm,   na.rm = TRUE), 3),
    SE   = round(SD / sqrt(N),                  3),
    .groups = "drop"
  )
print(summary_table)

# ── 8. Label positions for plot ───────────────────────────────────────────────
label_pos <- tea_leaf_analysis %>%
  group_by(clone, leaf_stage) %>%
  summarise(label_y = max(leaf_l_cm, na.rm = TRUE) + 0.5,
            .groups = "drop")

cld_df <- cld_df %>%
  left_join(label_pos, by = c("clone", "leaf_stage"))

# ── 9. Boxplot ────────────────────────────────────────────────────────────────
ggplot(tea_leaf_analysis, aes(x = clone, y = leaf_l_cm, fill = leaf_stage)) +

  geom_boxplot(position     = position_dodge(0.8),
               width         = 0.6,
               outlier.shape = 21,
               outlier.size  = 2,
               alpha         = 0.85) +

  geom_jitter(aes(color = leaf_stage),
              position = position_jitterdodge(jitter.width = 0.15,
                                              dodge.width  = 0.8),
              size  = 1.8,
              alpha = 0.5) +

  geom_text(data = cld_df,
            aes(x     = clone,
                y     = label_y,
                label = .group,
                group = leaf_stage),
            position    = position_dodge(0.8),
            size        = 4.5,
            fontface    = "bold",
            vjust       = 0,
            inherit.aes = FALSE) +

  # Colors for FML and YTL
  scale_fill_manual(values = c("FML" = "#D32F2F",    # red
                                "YTL" = "#00796B"),   # teal
                    name   = "Leaf Stage") +

  scale_color_manual(values = c("FML" = "#B71C1C",
                                 "YTL" = "#004D40"),
                     name   = "Leaf Stage") +

  labs(
    title    = "Leaf Length Comparison Across Tea Clones",
    subtitle = "FML vs YTL Leaf Stage | Letters indicate LSD significance (p < 0.05)",
    x        = "Clone",
    y        = "Leaf Length (cm)"
  ) +

  theme_bw() +
  theme(
    plot.title         = element_text(hjust = 0.5, face = "bold", size = 14),
    plot.subtitle      = element_text(hjust = 0.5, size = 10, color = "gray40"),
    axis.text.x        = element_text(angle = 45, hjust = 1, size = 11, face = "bold"),
    axis.text.y        = element_text(size = 10),
    axis.title         = element_text(size = 12, face = "bold"),
    legend.position    = "top",
    legend.title       = element_text(face = "bold", size = 11),
    legend.text        = element_text(size = 10),
    legend.key.size    = unit(1, "cm"),
    panel.grid.minor   = element_blank(),
    panel.grid.major.x = element_blank()
  )

# ── 10. Save plot ──────────────────────────────────────────────────────────────
ggsave("leaf_length_clone_stage_boxplot.png",
       width  = 14,
       height = 7,
       dpi    = 300)

# ── 11. Export tables ─────────────────────────────────────────────────────────
write.csv(as.data.frame(summary(pairs_result)), "LSD_FML_vs_YTL_per_clone.csv", row.names = FALSE)
write.csv(cld_df,                                "LSD_letters_clone_stage.csv",  row.names = FALSE)
write.csv(summary_table,                         "means_summary_clone_stage.csv", row.names = FALSE)
```
```
clone = assamica:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        4.477778 0.2867787 181 3.911918 5.043637 a     
 FML        8.022222 0.2867787 181 7.456363 8.588082 b     

clone = MSClone:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        4.250000 0.2150840 181 3.825605 4.674395 a     
 FML        7.277778 0.2027832 181 6.877655 7.677901 b     

clone = rosea:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.240000 0.2720622 181 2.703179 3.776821 a     
 FML        4.500000 0.2720622 181 3.963179 5.036821 b     

clone = tetraclone:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.680000 0.2720622 181 3.143179 4.216821 a     
 FML        7.581818 0.2594011 181 7.069979 8.093657 b     

clone = uga19:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.016667 0.3512308 181 2.323633 3.709700 a     
 FML        6.150000 0.2720622 181 5.613179 6.686821 b     

clone = uga46:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.400000 0.3251765 181 2.758376 4.041624 a     
 FML        6.050000 0.2720622 181 5.513179 6.586821 b     

clone = uga52:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.500000 0.3041748 181 2.899815 4.100185 a     
 FML        8.000000 0.2720622 181 7.463179 8.536821 b     

clone = uga68:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.883333 0.3512308 181 3.190300 4.576367 a     
 FML        5.927273 0.2594011 181 5.415434 6.439112 b     

clone = uga90:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        3.875000 0.3041748 181 3.274815 4.475185 a     
 FML        6.510000 0.2720622 181 5.973179 7.046821 b     

clone = yunnan:
 leaf_stage   emmean        SE  df lower.CL upper.CL .group
 YTL        4.688889 0.2867787 181 4.123029 5.254748 a     
 FML        5.453846 0.2386143 181 4.983023 5.924670 b   
```
```
# ── 6. EMmeans — pairwise FML vs YTL within each clone ───────────────────────
> emm <- emmeans(leaf_l_aov, ~ leaf_stage | clone)
> 
> # Pairwise comparison FML vs YTL per clone
> pairs_result <- pairs(emm, adjust = "none")
> summary(pairs_result)
clone = assamica:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    3.544 0.406 181   8.739  <.0001

clone = MSClone:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    3.028 0.296 181  10.243  <.0001

clone = rosea:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    1.260 0.385 181   3.275  0.0013

clone = tetraclone:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    3.902 0.376 181  10.380  <.0001

clone = uga19:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    3.133 0.444 181   7.053  <.0001

clone = uga46:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    2.650 0.424 181   6.250  <.0001

clone = uga52:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    4.500 0.408 181  11.027  <.0001

clone = uga68:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    2.044 0.437 181   4.681  <.0001

clone = uga90:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    2.635 0.408 181   6.457  <.0001

clone = yunnan:
 contrast  estimate    SE  df t.ratio p.value
 FML - YTL    0.765 0.373 181   2.050  0.0418
```
## 
```
lsd_clone <- LSD.test(leaf_l_aov,trt     = "clone", p.adj   = "none",console = TRUE)
```
```
          leaf_l_cm groups
assamica    6.250000      a
uga52       6.000000      a
MSClone     5.852941      a
tetraclone  5.723810     ab
uga90       5.338889     bc
uga68       5.205882     bc
yunnan      5.140909      c
uga19       4.975000      c
uga46       4.958824      c
rosea       3.870000      d
```
## Interaction
```

               leaf_l_cm groups
assamica:FML    8.022222      a
uga52:FML       8.000000      a
tetraclone:FML  7.581818     ab
MSClone:FML     7.277778      b
uga90:FML       6.510000      c
uga19:FML       6.150000     cd
uga46:FML       6.050000     cd
uga68:FML       5.927273     cd
yunnan:FML      5.453846      d
yunnan:YTL      4.688889      e
rosea:FML       4.500000      e
assamica:YTL    4.477778      e
MSClone:YTL     4.250000     ef
uga68:YTL       3.883333    efg
uga90:YTL       3.875000    efg
tetraclone:YTL  3.680000     fg
uga52:YTL       3.500000      g
uga46:YTL       3.400000      g
rosea:YTL       3.240000      g
uga19:YTL       3.016667      g
```
```
library(agricolae)
library(emmeans)
library(multcomp)
library(dplyr)
library(ggplot2)

# ── 1. Fit model ──────────────────────────────────────────────────────────────
leaf_w_aov <- aov(leaf_w_cm ~ clone * leaf_stage, data = tea_leaf_analysis)


# ── 3. LSD for clone ──────────────────────────────────────────────────────────
lsd_clone_w <- LSD.test(leaf_w_aov,
                      trt     = "clone",
                      p.adj   = "none",
                      console = TRUE)
lsd_clone_w$groups


# ── 5. LSD for interaction (clone x leaf_stage) ───────────────────────────────
lsd_interaction_w <- LSD.test(leaf_w_aov,
                             trt     = c("clone", "leaf_stage"),
                             p.adj   = "none",
                             console = TRUE)
lsd_interaction_w$groups

# ── 6. EMmeans — pairwise FML vs YTL within each clone ───────────────────────
emm1 <- emmeans(leaf_w_aov ~ leaf_stage | clone)

# Pairwise comparison FML vs YTL per clone
pairs_result1 <- pairs(emm1, adjust = "none")
summary(pairs_result1)

cld_result <- multcomp::cld(emm1, adjust  = "none", Letters = letters, alpha   = 0.05)
                                                   
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
 print(cld_df)
```
```
Compact letter display
cld_result <- multcomp::cld(emm1, adjust  = "none", Letters = letters, alpha   = 0.05)
                                                   
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
 print(cld_df)
```
```
  fresh_wt_g groups
tetraclone  0.5167143      a
assamica    0.4045556      b
yunnan      0.3358182      c
uga52       0.3267222     cd
uga46       0.2784706     de
uga90       0.2737556     ef
MSClone     0.2678235     ef
uga19       0.2529375     ef
uga68       0.2252353      f
rosea       0.1655000      g
```
```
library(agricolae)
library(emmeans)
library(multcomp)
library(dplyr)
library(ggplot2)

# ── 1. Fit model ──────────────────────────────────────────────────────────────
fw_aov <- aov(fresh_wt_g~ clone * leaf_stage, data = tea_leaf_analysis)


# ── 3. LSD for clone ──────────────────────────────────────────────────────────
lsd_fw_aov <- LSD.test(fw_aov,
                      trt     = "clone",
                      p.adj   = "none",
                      console = TRUE)

# ── 5. LSD for interaction (clone x leaf_stage) ───────────────────────────────
lsd_interaction_w <- LSD.test(fw_aov,
                             trt     = c("clone", "leaf_stage"),
                             p.adj   = "none",
                             console = TRUE)

# ── 6. EMmeans — pairwise FML vs YTL within each clone ───────────────────────
emm2 <- emmeans(fw_aov, ~ leaf_stage | clone)
pairs(emm2)

# Pairwise comparison FML vs YTL per clone
pairs_result1 <- pairs(emm2, adjust = "none")
summary(pairs_result1)

cld_result <- multcomp::cld(emm2, adjust  = "none", Letters = letters, alpha   = 0.05)
                                                   
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
 print(cld_df)
```

```
library(agricolae)
library(emmeans)
library(multcomp)
library(dplyr)
library(ggplot2)

# ── 1. Fit model ──────────────────────────────────────────────────────────────
dw_aov <- aov(dry_wt_g~ clone * leaf_stage, data = tea_leaf_analysis)


# ── 3. LSD for clone ──────────────────────────────────────────────────────────
lsd_dw_aov <- LSD.test(dw_aov,
                      trt     = "clone",
                      p.adj   = "none",
                      console = TRUE)

# ── 5. LSD for interaction (clone x leaf_stage) ───────────────────────────────
lsd_interaction_dw <- LSD.test(dw_aov,
                             trt     = c("clone", "leaf_stage"),
                             p.adj   = "none",
                             console = TRUE)

# ── 6. EMmeans — pairwise FML vs YTL within each clone ───────────────────────
emm3 <- emmeans(dw_aov, ~ leaf_stage | clone)
pairs(emm3)

# Pairwise comparison FML vs YTL per clone
pairs_result2 <- pairs(emm3, adjust = "none")
summary(pairs_result2)

cld_result <- multcomp::cld(emm3, adjust  = "none", Letters = letters, alpha   = 0.05)
                                                   
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
 print(cld_df)
```
```
emm4 <- emmeans(dw_aov, ~ clone |  leaf_stage)
pairs(emm4)
```
```
leaf_w <- aov(leaf_w_cm ~ clone, data = set1)
summary(leaf_w)
(lsd_w=LSD.test(leaf_w, "clone", p.adj = "none"))
library(Rmisc)
(sd1 <- summarySE(set1, measurevar="leaf_l_cm", groupvars=c("clone")))
```
# means of set1, leaf_l, set2, leaf_l, leaf_w_cm,
```
0.18164203 0.17392527 0.09213517 0.21797044 0.14700718 0.16329932 0.09449112 0.17779514 0.16556181 0.12632019

0.3581503 0.1667756 0.1914854 0.2766087 0.2929733 0.2574447 0.5631262 0.3145244 0.1791647 0.4231468

0.05638273 0.05244044 0.04163332 0.08164966 0.08850612 0.04738035 0.05590170 0.07031674 0.06664806 0.05719795

0.08940821 0.06286838 0.04422166 0.13092172 0.06699917 0.14544949 0.13000000 0.09841723 0.06633250 0.18565413
```
```
library(agricolae)
library(emmeans)
library(multcomp)


# 1. Fit model
leaf_w_aov <- aov(leaf_w_cm ~ clone * leaf_stage, data = tea_leaf_analysis)


# 6. EMmeans — pairwise FML vs YTL within each clone 
emm1 <- emmeans(leaf_w_aov ~ leaf_stage | clone)

# Pairwise comparison FML vs YTL per clone
pairs_result1 <- pairs(emm1, adjust = "none")
summary(pairs_result1)

cld_result <- multcomp::cld(emm1, adjust  = "none", Letters = letters, alpha   = 0.05)
                                                   
cld_df <- as.data.frame(cld_result)
cld_df$.group <- trimws(cld_df$.group)
 print(cld_df)
                                                
```