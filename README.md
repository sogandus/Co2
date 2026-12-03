# Co2
import numpy as np
import pandas as pd
import seaborn as sns
from sklearn import linear_model
import sklearn.metrics as sm
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
%matplotlib inline
df =pd.read_csv('co2 (2).csv')
sns.countplot(x="outl',data=df)
plt.subplots(figsize=(9,9)) sns.heatmap(df.corr(),annot=True)
x= df.drop("out1",axis=1) x=x.drop("fuelcomb" , axis=1) x=x. drop("cylandr", axis=1) y=df. out1
x_train,x_test, y_train, y_test=train_test split(X, y,test_size-0.2)
model=linear_model.LinearRegression()
model.fit(x_train,y_train)
out_robot=model.predict(x_test)
np.set_printoptions(threshold=20)   # فقط ۲۰ تا نشون بده
print(out_robot)
plt.scatter(x_test,y_test,color='red')
plt.show()
y_pred= model.predict(x_test)
plt.scatter(x_test,y_test,color='red')
plt.plot(x_test,out_robot,color='black',linewidth=2)
plt.show()
