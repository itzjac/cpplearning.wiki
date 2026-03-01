

<table align="center" border="1" cellpadding="1" cellspacing="1" style="height:300px; width:600px" summary="When and why a containers should be picked up">
	<caption>Containers usage in the Standard library</caption>
	<thead>
		<tr>
			<th scope="row">&nbsp;</th>
			<th scope="row">Description</th>
			<th scope="row">Implementation</th>
			<th scope="row">Best case</th>
			<th scope="row">Worst case</th>
			<th scope="col">Insert</th>
			<th scope="col">Remove</th>
			<th scope="col">Look up</th>
			<th scope="col">&nbsp;</th>
			<th scope="col">&nbsp;</th>
			<th scope="col">&nbsp;</th>
			<th scope="col">&nbsp;</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th scope="row">List</th>
			<th scope="row">Fast insertion and deletion<br />
			<br />
			Sequencial access</th>
			<th scope="row">Abstraction for a doubly linked list</th>
			<th scope="row">Good for storing an unpredictable number<br />
			of items specially if it fluctuates<br />
			<br />
			Lots of inserts and deletes<br />
			<br />
			Many items unknown amount</th>
			<th scope="row">Store small data (a 32 bit integer for<br />
			example will account for 96 bits in total)<br />
			<br />
			Can rapidly lead to bad memory fragmentation<br />
			<br />
			If you need constant time random access</th>
			<td>O(1)</td>
			<td>O(1)</td>
			<td>O(n)</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Vectors</th>
			<th scope="row">Fastest iteration<br />
			<br />
			Random access</th>
			<th scope="row">The default allocator will just double the<br />
			size of the internal&nbsp; buffer when current<br />
			capacity is reached<br />
			<br />
			Compilers may use different strategies&nbsp;<br />
			<br />
			Efficient when pushing back<br />
			<br />
			Deleting and removing in the middle of<br />
			the vector is very expensive<br />
			<br />
			Random access and low latency reads</th>
			<th scope="row">Consider it when you have a rough<br />
			idea of the number of items<br />
			<br />
			Data can be either added all in<br />
			one go<br />
			<br />
			Access the contents in any order</th>
			<th scope="row">Do frequent inserts/deletes anywhere<br />
			other than the back of the vector<br />
			<br />
			Don&#39;t know how much data to put in it</th>
			<td>O()</td>
			<td>&nbsp;</td>
			<td>O(1)</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Dequeu</th>
			<th scope="row">Dynamic one dimentional array<br />
			<br />
			The size of the buffer may possibly<br />
			be greater&nbsp; than the size of the data<br />
			<br />
			Similar to vector<br />
			<br />
			Add/Remove from head and tail</th>
			<th scope="row">Efficient when appending front or back</th>
			<th scope="row">Growing the buffer is very costly<br />
			<br />
			No mechanism to reserve buffer<br />
			<br />
			Internal buffer memory may not shrink<br />
			when the container is cleared<br />
			<br />
			Don&#39;t insert in the middle</th>
			<th scope="row">&nbsp;</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>O(1)</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Map</th>
			<th scope="row">Sorted associative container that represents<br />
			an abstraction of an ordered,&nbsp;<br />
			unique key</th>
			<th scope="row">Typically implemented as a binary search tree</th>
			<th scope="row">Sorted order<br />
			<br />
			Sorted inforced real time<br />
			<br />
			Filter out duplicates<br />
			<br />
			Store data appending to existing data access&nbsp;<br />
			contents in any orde<br />
			<br />
			The need for compatibility with C style arrays<br />
			<br />
			Not good when doing frequent inserts or<br />
			deletes anywhere than back or front</th>
			<th scope="row">Size of your data items is very small</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>O(1)</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Multimap</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Set</th>
			<th scope="row">Associative container of an ordered unique key.<br />
			The value is itself the key</th>
			<th scope="row">Implemented as a binary tree sparse hash set,<br />
			dense hast set</th>
			<th scope="row">Sorted order<br />
			<br />
			Sorted inforced real time<br />
			<br />
			Filter out duplicates<br />
			<br />
			&nbsp;</th>
			<th scope="row">Can&#39;t use third party hash<br />
			<br />
			Nature of data means doesn&#39;t has<br />
			well (many collisions)<br />
			<br />
			The size of your data is very small.<br />
			<br />
			Cannot afford to accet the fact that access<br />
			is not in constant time<br />
			You can get away with using a has set</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>O(log N)&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Multiset</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Queue</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<th scope="row">Stack</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<th scope="row">&nbsp;</th>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
			<td>&nbsp;</td>
		</tr>
	</tbody>
</table>


