---
title: "Semester Project"
author: "Daniel Van Gorkum"
date: "December 09, 2025"
format: html
editor: visual
execute:
  echo: true
  warning: false
  message: false
  keep-md: true
---

## Load Libraries


::: {.cell}

```{.r .cell-code}
library(tidyverse)
library(ggplot2)
library(dplyr)
library(knitr)
```
:::


# Introduction

In this project I will be analyzing NBA players statistics to explore performance across their different positions, teams, and other metrics. The dataset includes player level statistics such as points, assists, rebounds, offense and defense efficiency, box plus minus, and more.


::: {.cell}

```{.r .cell-code}
nba_data <- read_csv("https://raw.githubusercontent.com/NocturneBear/NBA-Data-2010-2024/main/regular_season_totals_2010_2024.csv")

head(nba_data)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 6 × 57
  SEASON_YEAR    TEAM_ID TEAM_ABBREVIATION TEAM_NAME GAME_ID GAME_DATE          
  <chr>            <dbl> <chr>             <chr>     <chr>   <dttm>             
1 2022-23     1610612744 GSW               Golden S… 002220… 2023-04-09 00:00:00
2 2020-21     1610612749 MIL               Milwauke… 002200… 2020-12-29 00:00:00
3 2013-14     1610612751 BKN               Brooklyn… 002130… 2013-12-16 00:00:00
4 2013-14     1610612757 POR               Portland… 002130… 2013-12-14 00:00:00
5 2018-19     1610612745 HOU               Houston … 002180… 2019-04-07 00:00:00
6 2012-13     1610612745 HOU               Houston … 002120… 2013-02-05 00:00:00
# ℹ 51 more variables: MATCHUP <chr>, WL <chr>, MIN <dbl>, FGM <dbl>,
#   FGA <dbl>, FG_PCT <dbl>, FG3M <dbl>, FG3A <dbl>, FG3_PCT <dbl>, FTM <dbl>,
#   FTA <dbl>, FT_PCT <dbl>, OREB <dbl>, DREB <dbl>, REB <dbl>, AST <dbl>,
#   TOV <dbl>, STL <dbl>, BLK <dbl>, BLKA <dbl>, PF <dbl>, PFD <dbl>,
#   PTS <dbl>, PLUS_MINUS <dbl>, GP_RANK <dbl>, W_RANK <dbl>, L_RANK <dbl>,
#   W_PCT_RANK <dbl>, MIN_RANK <dbl>, FGM_RANK <dbl>, FGA_RANK <dbl>,
#   FG_PCT_RANK <dbl>, FG3M_RANK <dbl>, FG3A_RANK <dbl>, FG3_PCT_RANK <dbl>, …
```


:::

```{.r .cell-code}
colnames(nba_data)
```

::: {.cell-output .cell-output-stdout}

```
 [1] "SEASON_YEAR"       "TEAM_ID"           "TEAM_ABBREVIATION"
 [4] "TEAM_NAME"         "GAME_ID"           "GAME_DATE"        
 [7] "MATCHUP"           "WL"                "MIN"              
[10] "FGM"               "FGA"               "FG_PCT"           
[13] "FG3M"              "FG3A"              "FG3_PCT"          
[16] "FTM"               "FTA"               "FT_PCT"           
[19] "OREB"              "DREB"              "REB"              
[22] "AST"               "TOV"               "STL"              
[25] "BLK"               "BLKA"              "PF"               
[28] "PFD"               "PTS"               "PLUS_MINUS"       
[31] "GP_RANK"           "W_RANK"            "L_RANK"           
[34] "W_PCT_RANK"        "MIN_RANK"          "FGM_RANK"         
[37] "FGA_RANK"          "FG_PCT_RANK"       "FG3M_RANK"        
[40] "FG3A_RANK"         "FG3_PCT_RANK"      "FTM_RANK"         
[43] "FTA_RANK"          "FT_PCT_RANK"       "OREB_RANK"        
[46] "DREB_RANK"         "REB_RANK"          "AST_RANK"         
[49] "TOV_RANK"          "STL_RANK"          "BLK_RANK"         
[52] "BLKA_RANK"         "PF_RANK"           "PFD_RANK"         
[55] "PTS_RANK"          "PLUS_MINUS_RANK"   "AVAILABLE_FLAG"   
```


:::
:::


# Per 36 mins stats


::: {.cell}

```{.r .cell-code}
nba_clean <- nba_data %>%
  mutate(
    PTS_per36 = (PTS / MIN) * 36,
    AST_per36 = (AST / MIN) * 36,
    REB_per36 = (REB / MIN) * 36
  ) %>%
  select(SEASON_YEAR, TEAM_ABBREVIATION, PTS, AST, REB, PTS_per36, AST_per36, REB_per36)

head(nba_clean)
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 6 × 8
  SEASON_YEAR TEAM_ABBREVIATION   PTS   AST   REB PTS_per36 AST_per36 REB_per36
  <chr>       <chr>             <dbl> <dbl> <dbl>     <dbl>     <dbl>     <dbl>
1 2022-23     GSW                 157    47    58     118.       35.2      43.5
2 2020-21     MIL                 144    32    45     108        24        33.8
3 2013-14     BKN                 130    35    42      97.5      26.2      31.5
4 2013-14     POR                 139    41    46     104.       30.8      34.5
5 2018-19     HOU                 149    34    52     112.       25.5      39  
6 2012-13     HOU                 140    35    48     105        26.2      36  
```


:::
:::



::: {.cell}

```{.r .cell-code}
team_stats <- nba_clean %>%
group_by(TEAM_ABBREVIATION) %>%
summarize(
Avg_PTS_per36 = mean(PTS_per36, na.rm = TRUE),
Avg_AST_per36 = mean(AST_per36, na.rm = TRUE),
Avg_REB_per36 = mean(REB_per36, na.rm = TRUE),
NumPlayers = n()
) %>%
arrange(desc(Avg_PTS_per36))


kable(team_stats)
```

::: {.cell-output-display}


|TEAM_ABBREVIATION | Avg_PTS_per36| Avg_AST_per36| Avg_REB_per36| NumPlayers|
|:-----------------|-------------:|-------------:|-------------:|----------:|
|GSW               |      82.54195|      20.07071|      32.97492|       1105|
|HOU               |      81.58076|      16.95867|      32.54499|       1112|
|NOP               |      81.31815|      18.44129|      33.11127|        882|
|DEN               |      81.28822|      18.88555|      33.11689|       1113|
|LAC               |      80.93549|      17.60441|      32.37641|       1112|
|OKC               |      80.83759|      16.46571|      33.53844|       1112|
|SAS               |      80.07010|      18.65079|      32.53078|       1111|
|PHX               |      79.86541|      17.50752|      32.18252|       1113|
|MIL               |      79.81900|      17.79089|      33.01715|       1113|
|MIN               |      79.77027|      17.57907|      32.13318|       1104|
|SAC               |      79.52034|      17.17184|      31.98613|       1112|
|BKN               |      79.49070|      17.40320|      32.31335|        964|
|LAL               |      79.48976|      17.43292|      33.04822|       1111|
|ATL               |      79.34687|      18.24755|      31.79698|       1107|
|POR               |      79.34127|      16.28731|      32.57161|       1114|
|BOS               |      79.21927|      18.00466|      32.29748|       1111|
|DAL               |      79.14349|      17.17127|      31.46527|       1115|
|TOR               |      79.13082|      16.85465|      31.92426|       1112|
|IND               |      78.96533|      17.50038|      32.29899|       1112|
|WAS               |      78.84426|      17.89704|      31.78084|       1112|
|UTA               |      78.47944|      16.89294|      32.84243|       1112|
|PHI               |      78.04654|      17.69647|      32.32223|       1113|
|MIA               |      77.78108|      17.11357|      31.27767|       1113|
|CLE               |      77.78019|      17.01268|      31.88185|       1105|
|NYK               |      77.41159|      15.99154|      32.50087|       1106|
|MEM               |      77.11075|      17.16035|      32.37044|       1113|
|CHI               |      76.97266|      17.35080|      32.88722|       1105|
|CHA               |      76.55089|      17.04697|      31.88183|       1105|
|DET               |      76.38866|      16.47302|      32.23689|       1106|
|ORL               |      76.24412|      16.88856|      32.23342|       1113|
|NJN               |      69.51459|      15.21020|      30.13030|        148|
|NOH               |      69.38281|      15.48913|      30.52869|        230|


:::
:::


# Visual: Points vs Assists


::: {.cell}

```{.r .cell-code}
ggplot(nba_clean, aes(x=AST_per36, y=PTS_per36)) +
geom_point(alpha=0.7, color="blue") +
labs(title="Points vs Assists per 36 Minutes",
x="Assists per 36 Minutes",
y="Points per 36 Minutes") +
theme_minimal()
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-5-1.png){width=672}
:::
:::


We can see here that there is an overall upwards correlation between assists per 36 minutes and points per 36 minutes. This is by team and would make sense because most teams are making passes to create plays to then create more points, some points where you have more points with less assists are most likely due to singular players making their own plays and not passing the ball and just shooting with no assists. We see some major clusters within the plots but we do see an overall positive correlation between assists and points.

# Top 5 Teams by Average Points per 36


::: {.cell}

```{.r .cell-code}
top_teams <- team_stats %>% slice(1:5) %>% pull(TEAM_ABBREVIATION)

ggplot(nba_clean %>% filter(TEAM_ABBREVIATION %in% top_teams),
aes(x=TEAM_ABBREVIATION, y=PTS_per36, fill=TEAM_ABBREVIATION)) +
geom_boxplot(alpha=0.7) +
labs(title="Distribution of Points per 36 Minutes for Top 5 Teams",
x="Team",
y="Points per 36 Minutes") +
theme_minimal() +
theme(legend.position="none")
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-6-1.png){width=672}
:::
:::


All 5 of the teams are very similar when it comes to points per 36 minutes. The two teams that have scored the most max points are the Golden State Warriors and the Houston Rockets, and we see that the highest upper 0.75 being the Golden State Warriors, along with having the highest mean points per 36 minutes.

# Points per Field Goal Attempt. Are some teams much more efficient?


::: {.cell}

```{.r .cell-code}
library(dplyr)
library(ggplot2)

team_eff <- nba_data %>%
  group_by(TEAM_ABBREVIATION) %>%
  summarize(
    total_pts = sum(PTS, na.rm = TRUE),
    total_fga = sum(FGA, na.rm = TRUE),
    pts_per_fga = total_pts / total_fga
  ) %>%
  arrange(desc(pts_per_fga))

ggplot(team_eff, aes(x=reorder(TEAM_ABBREVIATION, pts_per_fga), 
                     y=pts_per_fga, 
                     fill=pts_per_fga)) +
  geom_col() +
  coord_flip() +
  scale_fill_gradient(low="steelblue", high="darkred") +
  labs(
    title="NBA Team Offensive Efficiency",
    subtitle="Points per Field Goal Attempt",
    x="Team",
    y="Points per FGA"
  ) +
  theme_minimal()
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-7-1.png){width=672}
:::
:::


Points per field goal attempt is a good indicator of offensive efficiency where just field goal percentage isn't the best factor when you have 2 and 3 point shot attempts. The worst team for points per field goal attempt is the New York Nets or New Jersey Nets at 1.16 which isn't much different than the highest being the Los Angeles Clippers at 1.28. This isn't however adjusting to free throws that could be considered as a point, especially for an-one opportunities close to the basket.

# Home vs Away, is there a difference?


::: {.cell}

```{.r .cell-code}
library(dplyr)
library(ggplot2)

nba_home_away <- nba_data %>%
  mutate(
    HOME_AWAY = ifelse(grepl("vs", MATCHUP), "Home", "Away")
  )
team_home_away <- nba_home_away %>%
  group_by(TEAM_ABBREVIATION, HOME_AWAY) %>%
  summarize(
    avg_plus_minus = mean(PLUS_MINUS, na.rm = TRUE),
    games = n(),
    .groups = "drop"
  )
ggplot(team_home_away, 
       aes(x=reorder(TEAM_ABBREVIATION, avg_plus_minus), 
           y=avg_plus_minus, 
           fill=HOME_AWAY)) +
  geom_col(position = "dodge") +
  coord_flip() +
  labs(
    title="NBA Home vs Away Performance",
    subtitle="Average Plus-Minus by Team",
    x="Team",
    y="Avg Plus-Minus"
  ) +
  scale_fill_manual(values=c("Home"="steelblue", "Away"="darkred")) +
  theme_minimal()
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-8-1.png){width=672}
:::
:::


When looking at box plus minus for home vs away we see that on average every team performs better at home than away. The only team that is somewhat close is the New York Nets where both home and away are very negative with home being around -5 and away being close to -8. This indicates that there is a significant impact with home games in the NBA with some teams being significantly positive plus minus at home compared to a significant negative plus minus away.


::: {.cell}

```{.r .cell-code}
# Convert wide team averages (PTS/AST/REB per 36) into long format
team_stats_long <- team_stats %>%
  pivot_longer(
    cols = c(Avg_PTS_per36, Avg_AST_per36, Avg_REB_per36),
    names_to = "Stat",
    values_to = "Value"
  )

# Visualization: Compare PTS, AST, and REB per 36 minutes by team
ggplot(team_stats_long, aes(x=reorder(TEAM_ABBREVIATION, Value), 
                            y=Value, 
                            fill=Stat)) +
  geom_col(position = "dodge") +
  coord_flip() +
  labs(
    title = "Team Comparison: Scoring, Assists, and Rebounds (Per 36 Minutes)",
    subtitle = "All mostly positivley correlated",
    x = "Team",
    y = "Per-36 Value",
    fill = "Statistic"
  ) +
  scale_fill_manual(
    values = c("Avg_PTS_per36" = "firebrick",
               "Avg_AST_per36" = "steelblue",
               "Avg_REB_per36" = "darkgreen"),
    labels = c("Points", "Assists", "Rebounds")
  ) +
  theme_minimal()
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-9-1.png){width=672}
:::
:::


Per 36 minutes we see a relative correlation between all 3 statistics that are all mostly positively correlated.

# Do players who draw fouls actually covert free throws?


::: {.cell}

```{.r .cell-code}
library(tidyverse)
library(ggplot2)

# Build dataset using fouls drawn and free throw attempts
fta_data <- nba_data %>%
  filter(MIN > 0) %>%
  mutate(
    fouls_drawn_rate = PFD / MIN,   # fouls drawn per minute
    fta_rate = FTA / MIN            # free throw attempts per minute
  )

ggplot(fta_data, aes(x = fouls_drawn_rate, y = fta_rate,
                     color = TEAM_ABBREVIATION)) +
  
  geom_point(alpha = 0.6, size = 1.8) +
  
  geom_smooth(method = "lm", se = FALSE, color = "black", linewidth = 1) +
  
  labs(
    title = "Fouls Drawn vs. Free Throw Attempts",
    subtitle = "Do players actually get rewarded with free throws when they draw contact?",
    x = "Fouls Drawn per Minute",
    y = "Free Throw Attempts per Minute",
    color = "Team"
  ) +
  
  theme_minimal() +
  theme(legend.position = "none")
```

::: {.cell-output-display}
![](Personal_Project_files/figure-html/unnamed-chunk-10-1.png){width=672}
:::
:::


## **Conclusion**

Overall, this project provided a detailed look into NBA player and team performance using a variety of statistical measures and visualizations. By standardizing many key metrics on a per-36-minutes basis, we were able to compare production across players and teams more fairly and uncover meaningful trends within the league.

The analysis showed a clear positive relationship between assists and scoring, reinforcing the idea that ball movement is strongly connected to offensive efficiency. When examining the top teams by scoring output, we observed that organizations like the Warriors and Rockets consistently produce high offensive numbers, both in terms of peak performance and average player contributions. The metrics involving points per field goal attempt further highlighted which teams maximize their shot opportunities, revealing relatively tight efficiency differences across the league but still distinguishing top performers like the Clippers.

The home-versus-away analysis showed one of the clearest trends in the project: every team benefits significantly from playing at home. Plus-minus values were overwhelmingly higher in home games, suggesting the combined influence of comfort, crowd energy, and travel fatigue on performance. This effect was especially noticeable for several teams that struggle heavily on the road.

We also compared scoring, assisting, and rebounding profiles for each team, and found that these core statistics are generally positively correlated—teams that excel in one of these fundamental areas tend to perform well in the others. This reflects broader team identities and systems that emphasize strong all-around play rather than singular strengths.

Finally, the analysis of fouls drawn versus free-throw attempts provided an interesting look at how often players actually convert contact into scoring opportunities. While there was a clear positive relationship overall, the variability across teams suggests differences in style of play, officiating outcomes, and strategic focus on attacking the basket. Some teams consistently translate drawn fouls into trips to the line, while others draw contact that does not always result in free throws, which may reflect perimeter-heavy play styles or more pass-focused offenses.

Taken together, these findings highlight important aspects of NBA performance: efficiency, playstyle differences, team structure, and the advantage of home court. By exploring both basic and more nuanced metrics, this project demonstrates how statistical analysis can deepen our understanding of how teams succeed and how individual contributions shape overall performance across the league.
