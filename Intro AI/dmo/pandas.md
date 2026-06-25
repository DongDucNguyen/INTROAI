import pandas as pd

1. Basic pandas
print(pd.DataFrame({'Bob': ['I liked it.', 'It was awful.'], 
               'Sue': ['Pretty good.', 'Bland.']},
              index=['Product A', 'Product B']))

print(pd.Series([1, 2, 3, 4, 5]))

print(pd.Series([30, 35, 40], index=['2015 Sales', '2016 Sales', '2017 Sales'], name='Product A'))

"pd.read_csv(file_path)"
".shape" to describe how large the resulting DataFrame is
".head" - first five rows
".to_csv(filename)" save a pandas to csv file

2. Indexing, Selecting & Assigning
<dfName>.<rowName> = <dfName>[<rowname : string>]
to point into some specific element we can add [idx] after indexing.
.iloc[<format row in idx or list>, <format column in index>]
.loc[<format row in idx or list>, <column name in string or list of string>]
.loc[<condition of the destination>]
when using multiple condition cases we use () and & or | to separate every condition
using set_index[<col name in string>]
Assigning data by using = method (an element or a list of elements)

3.Summary Functions and Maps
describe() output changes based on the data type of the input.
mean() to calculate the average of a numeric column
unique() to collect all unique value of a column
median of the column in the DataFrame using median() method
value_counts() To see a list of unique values and how often they occur in the dataset
.map(func) to apply a function to all value in selected list
.apply(func, axis="") - func is modify column or row by call their name axis = "columns" or "index"
if we use - all elemets in this column will be substract to a value after - sign
df also support automapping value: Ex: reviews.country + " - " + reviews.region_1
.idxmax() return the index that has the max value

4. Grouping and Sorting

use groupby() operation to group data
.value_counts() = .groupby(<col name in string>).<col name>.count()
-> create a group of reviews which alloted (distributed) the same point values to the given column of data
for each group grab the column and count how many times it appear
we can group by multiple column by using a list of column names in string
.agg([<list of functions>]) let we run a bunch of different functions
A multi-index differs from a regular index in that it has multiple levels 
Multi-indices have several methods for dealing with their tiered structure which are absent for single-level indices. They also require two levels of labels to retrieve a value. Dealing with multi-index output is a common "gotcha" for users new to pandas.
reset_index() convert back to nomal index
.sort_values(by=<name func in string>, ascending=False/True)
we can sort by multi-index
.size() can use as count()
sort_index() sort by index

5. Data Types and Missing Values
.dtype returns data type
.dtypes returns the dtype of every column in the DataFrame
convert a column of one type into another wherever such a conversion makes sense by using the astype() function
To select NaN entries you can use pd.isnull() (or its companion pd.notnull()).
fillna("name") provides a few different strategies for mitigating such data.
.replace("value to replace", "the replaced value")
pd.isnull(df.col)

6. Renaming and Combining
.rename(columns={<col name in string>: <repalace col name in string>})
.rename(index={idx_val: <new val>, idx_val: <new val>})
.rename_axis(<name of row>, axis='rows')
.rename_axis("name of col", axis='columns')
concat(), join(), and merge()
merge() can do can also be done more simply with join()
pd.concat([<list of df>]). Given a list of elements, this function will smush those elements together along an axis.
.join(<joining df>, lsuffix='', rsuffix='') lets you combine different DataFrame objects which have an index in common.
use set index before join: .set_index()