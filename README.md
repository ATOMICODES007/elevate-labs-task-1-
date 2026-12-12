# STEP1: 
Downloaded the titanic dataset from kaggle work with.The dataset can be found in the archive folder.

# STEP2: 
Loaded the dataset into the main.ipynb and exported it as out.xlsx for reading purpose.

# STEP 3:
extracted info about the dataset before proceeding.

RangeIndex: 891 entries, 0 to 890
Data columns (total 12 columns):
 #   Column       Non-Null Count  Dtype  
---  ------       --------------  -----  
 0   PassengerId  891 non-null    int64  
 1   Survived     891 non-null    int64  
 2   Pclass       891 non-null    int64  
 3   Name         891 non-null    object 
 4   Sex          891 non-null    object 
 5   Age          714 non-null    float64
 6   SibSp        891 non-null    int64  
 7   Parch        891 non-null    int64  
 8   Ticket       891 non-null    object 
 9   Fare         891 non-null    float64
 10  Cabin        204 non-null    object 
 11  Embarked     889 non-null    object 
dtypes: float64(2), int64(5), object(5)
memory usage: 83.7+ KB

the below output determined the number of missing columns 


(891, 12)

PassengerId      0
Survived         0
Pclass           0
Name             0
Sex              0
Age            177
SibSp            0
Parch            0
Ticket           0
Fare             0
Cabin          687
Embarked         2
dtype: int64

# STEP 4:
filled missing age values with median as age is continous data. Embarked was filled with mode as its catogorical data.
cabin column was deleted because more than 50 % of entries are missing

# STEP 5:

one- hot encoding was done on embarked and sex was mapped to 0 and 1 for female and male

# STEP 6:

Standardisation was performed using standard scaler of sklearn.
the cleaned data without outliers is exported as an excel file

# STEP 7:

boxplot was carried out for cols like age, fare, sibsp and parch
these were the results 

![alt text](image-1.png)

sibsp and parch are not considered for removing outliers as they were not very significant outliers

outliers for age and fare were calculated using interquartile method 

length of old df and new df 825 - 675
