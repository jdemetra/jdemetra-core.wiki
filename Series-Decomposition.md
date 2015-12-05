# Default series decomposition

Additive decomposition
````
y_c=α∙cal+β∙out+γ∙reg+μ
````
Multiplicative decomposition
````
ln(y_c)-ln(lp)=α∙cal+β∙out+γ∙reg+μ
````
Decomposition of the regression effects
````
cal=[tde ee omhe]
out=[out_t out_s out_i]
reg=[reg_t reg_s reg_i reg_sa reg_y reg_u]
````

|Code|Description| y_lin | t | s | i | sa |
|----| ----------|-------|---|---|---|----|
| tde | Trading days (default, holidays, user-defined) | x |  | x | | |
| ee | Easter | x | | x | | |
| omhe | Other moving holidays | x | | x | | |
| AO | Additive outlier | x | | | x | x |
| TC | Transitory change | x | | | x | x |
| LS | Level shift | x | x | |  | x |
| SO, SLS | Seasonal outlier / seasonal level shift | x | | x |  | |
| Reg_i | Regression variables allocated to irregular, IV (p) | x | | x | | x |
| Reg_t | Regression variables allocated to trend, ramps, IV (p) | x | x | | | x |
| Reg_s | Regression variables allocated to seasonal, IV (p)| x | | x |  | |
| Reg_sa | Regression variables allocated to seas. adjusted | x | | |  | x |
| Reg_y | Regression variables removed before decomp.| | | | | |
| Reg_u | Regression variables unallocated to a component | x | p | p | p | p |

_p_ stands for partially, _IV(p)_ for intervention variables (partially)