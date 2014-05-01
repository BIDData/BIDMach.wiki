==Matrix Data Source==
A matrix datasource is a class which implements a block iterator over a set of input matrices. The input matrices can be dense or sparse. Each call to <code>next()</code> on the datasource returns an array of Mat instance (generic matrices). The length of this array is the same as the number of matrices in the source. For unsupervised learning, the datasource usually holds a single matrix and returns an array of length 1 on each call to <code>next()</code>. For supervised learning, there is usually a data matrix and a matrix of labels. They should have the same number of columns, since the column index references each input instance. You construct a matrix datasource like this:

<pre>
> val dopts = new MatDS.Options
> val m = new MatDS(Array(datamat, labelsmat), dopts)
</pre>

You can adjust the options even after creating the datasource. They are not used until you call <code>init</code> on the datasource. 