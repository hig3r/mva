# 時系列ライブラリ statsmodels.tsa (scikit-learnと対比して）

scikit-learnは，機械学習のためのライブラリでした．
典型的な使い方は，
```python
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
```
のように，モデルを作成し，(X_train, y_train)で学習させて母数を推定し，別の(X_test)に対するy_predを予測する，さらに精度を評価する，という流れでした．

statsmodels は，統計モデルのためのライブラリです．その中でも，statsmodels.tsaは，時系列データを扱うためのライブラリです．

表面的には用語や関数名や流儀が scikit-learn と異なります．

```python
from statsmodels.tsa.arima_process import ArmaProcess
ar = np.array([1, -0.9])
ma = np.array([1, 0.5])
AR_object = ArmaProcess(ar, ma)
simulated_data = AR_object.generate_sample(nsample=1000)
```


時系列データを扱うためのライブラリとしては，statsmodels.tsaが用意されています．