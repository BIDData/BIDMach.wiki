==ASCII Numeric Data==
The goal of data wrangling is to get data from outside BIDMach into a numeric form that it can process. In the simplest case, you may have some tabular numerical data in a text file that looks like this:

<pre>
1.2 4.3 5.4 0.2 0.1
0.2 7.2 8.0 1.5 3.2
...
</pre>

Assuming this is a regular table (same number of elements per row), you can read it straight into BIDMach with 

<pre>
val a = loadFMat(<filename>.txt)
</pre>

Its important that the filename ends in ".txt". That's the clue to the loader that this is a text file.
The file should contain numerical elements only (no letters or other symbols). The elements can be separated by spaces, commas or tabs (or a combination).  

You can also read integer data using "loadIMat", assuming the filename ends with ".txt". For double precision data the function is "loadDMat". 

===Sparse Matrices===

Sparse matrices come in a variety of forms, which will often require some custom code. But one common format is row/column/value triples, which will look like this:

<pre>
1 0 0.75
1 1 0.33
2 1 1.57
5 1 0.02
...
</pre>

The data are of mixed types: two integers and one float or double per line. But the double reader can handle all of them, so you can load this with "loadDMat". Note that loadFMat will sometimes work, but the float type can only hold 24 bits of integer precision. This wont work if the indices are bigger than 16 million.  After loading the triples with loadDMat, you can convert to a sparse matrix using "cols2sparse" like this:

<pre>
val a = loadDMat("<filename>")
val s = cols2sparse(a, [fliprc], [issorted], [ibase])
</pre> 

where the arguments in [] are optional. [fliprc] is a Boolean specifying where the indices are really row, column or flipped (column, row). [issorted] is a Boolean which specifies whether the data are already sorted in column major order, i.e. lexicographically by column, row. [ibase] is an integer {0,1} specifying where the input data are zero- (default) or one-based. zero-based row/column indices start at zero, while one-based start at one. For the example above (which must be zero-based), the data can be converted as 

<pre>
val s = cols2sparse(a)
</pre>

since the parameters default to fliprc=false, issorted=true, ibase=0. 

===Checking Sparse Matrices===
The complexities of generating large data often lead to "glitches". e.g. indices that are apparently sorted may contain out-of-order elements, or indices may be negative or otherwise out-of-range. You can check the integrity of a sparse matrix with 

<pre> 
s.check
</pre>

which checks index order and range. It will throw an exception if any problem is found, so that it can be used in the middle of an application program.  

==Table Parser (Tparse)==

BIDMach includes a parser for common tabular data formats (tab- or comma-separated). The data should be in ASCII format, divided into rows, and with the same number and types of elements in each row. Empty fields are fine, but there should be exactly k-1 separators on each line of a k-column table. The data format is specified in a schema file. The schema file for the sparse data file from the last section looks like this:

<pre>
int rows
int cols
float values
</pre>

To parse this file, we use the "tparse" binary which will be in BIDMach/bin. tparse is invoked like this:

<pre>
tparse -i <infile> -f <format_file> -o <output_prefix>
</pre>

where <output_prefix> is a partial file name for the collection of output files. The actual file names will be appended to the field names and field types. e.g. if the prefix is "c:/data/nytimes." with the above schema, the output files will be:

<pre>
c:/data/nytimes.rows.imat
c:/data/nytimes.cols.imat
c:/data/nytimes.values.fmat
</pre>

==Flex Tokenizer==

==Variable Types: Continuous, Discrete, Categorical==