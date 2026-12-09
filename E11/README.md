# E11 因子分析


## E11_01 因子分析
- 提出：なし

```Python
from sklearn.decomposition import FactorAnalysis
```
で使用できるscikit-learnのFactorAnalysisクラスでは．与えるデータは，`df`のような$n$行$p$列の元のサンプルです．計算済みの共分散行列や相関行列を与えることはできません．また，因子数は`n_components`パラメータで人間が指定します．

最近のバージョンでは，`rotation`パラメータで因子回転の方法を指定できます．

| `rotation` | 回転方法 | 結果 |
|---|---|---|
| `None`（既定） | 回転なし | 未回転の成分行列を `components_` に格納 |
| `'varimax'` | バリマックス回転（直交回転） | 回転後の成分行列を `components_` に格納 |
| `'quartimax'` | クォーティマックス回転（直交回転） | 回転後の成分行列を `components_` に格納 |
| `'promax'`，`'oblimin'` など | 非対応 | 指定できません |

`components_` の形状は `(因子数, 特徴量数)` です．特徴量を行，因子を列にした因子負荷量として見るには，`components_.T` を使います．

他の因子回転を行う場合は，`factor_analyzer`パッケージのFactorAnalyzerクラスを使用します．
```Python
from factor_analyzer import FactorAnalyzer
```
rotation='varimax'のように，回転方法を指定できます．他に，'promax'や'oblimin'などがあります

FactorAnalyzerクラスの`use_corr_matrix=True`とすると，元のデータ`df`でなく，共分散行列や相関行列を読み込んで計算することが可能になります．


[E11_01 fa.ipynb](mva_2026_E11_01_fa.ipynb) を実行して，データそのままの場合と，データを標準化した場合の因子分析の結果を観察しよう．それぞれの場合について，バリマックス回転を行った場合の因子負荷量を観察しよう．

## E11_02 因子分析の適用例
- 提出：Moodle
- 期限：2026-12-16 水13:30

E10_02 のデータに対して，そのまま，および，標準化したデータの因子分析を，因子数$m=2$で行おう．