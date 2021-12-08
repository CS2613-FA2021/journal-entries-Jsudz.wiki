## Arrays, Vectors, Matrices

As far as I can tell, the terms "vector" and "arrays" are often used interchangeably to refer to a 1*n or n*1 array in Matlab. Matrices are simply a 2D array. In Matlab all arrays are at least 2 dimensional (Matlab sees a 1D array of size 10 as a 1x10 array). Arrays are basically the key data structure in Matlab as it is often used for operating on sets of data rather than individual values. Arrays are slightly limited, however, as they cannot contain multiple data types.

Source for array facts: https://blogs.mathworks.com/loren/2006/08/09/essence-of-indexing/

## Tables
Tables can contain multiple data types, and have some other features like having column titles for more readable indexing. For these reasons, data is often imported to tables, since they can take any data that is contained in a spreadsheet, and they allow the programmer to refer to the columns by title rather than having to count columns and use a magic number as an index. However, they are limited in their functionality compared to matrices since Matlab can't always predict what data type will be contained in a given cell. For this reason, there many methods to convert tables into other structures. Tables can also be indexed using curly or round brackets. Using round brackets returns tables containing the data, whereas curly brackets extracts the data from the table, if data types match (i think, this bit is confusing)

Source: https://www.mathworks.com/help/matlab/matlab_prog/create-a-table.html
https://www.mathworks.com/help/matlab/tables.html