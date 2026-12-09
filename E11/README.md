# E11 因子分析


## E11_00 因子分析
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

[E11_00 fa.ipynb](mva_2026_E11_00_fa.ipynb) を実行して，データそのままの場合と，データを標準化した場合の因子分析の結果を観察しよう．それぞれの場合について，バリマックス回転を行った場合の因子負荷量を観察しよう．

## E11_01 主成分分析の適用例
- 提出：Moodle
- 期限：2026-12-16 水13:30

[E10_01_pca.ipynb](./../E10/mva_2026_E10_01_pca.ipynb)を参考にして
E11_01の各自のデータに対して，標準化して．主成分分析を$m=2$で行おう．

## E11_02 因子分析の適用例
- 提出：Moodle
- 期限：2026-12-16 水13:30

[E11_00 fa.ipynb](mva_2026_E11_00_fa.ipynb) を参考にして
E11_02の各自のデータに対して，標準化して．因子分析を$m=2$で行おう．
因子空間の回転を，
- 回転なし
- 'varimax'
- 'quartimax'
の3種類で行い，因子負荷量を図示しよう．


## E11_03 FactorAnalysis クラスと様々な因子回転
- 提出：なし

FactorAnalysis クラスの `fit` メソッドは，データを与えると，因子負荷量行列（成分行列）を計算します．

斜交回転を含む他の因子回転を行う場合は，`factor_analyzer`パッケージのFactorAnalyzerクラスを使用します．
```Python
from factor_analyzer import FactorAnalyzer
```
`rotation='varimax'`のように，回転方法を指定できます．他に，'promax'や'oblimin'などがあります

FactorAnalyzerクラスの`use_corr_matrix=True`とすると，元のデータ`df`でなく，共分散行列や相関行列を読み込んで計算することが可能になります．