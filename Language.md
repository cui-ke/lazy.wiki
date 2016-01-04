# Introduction to the Node Schema Language (part I)
This section presents the basic elements of the Lazy node schema language. The examples are based on a simple database that stores information about a digital museum. The database schema is as follows ((key attributes are in bold):

    Work (wno, author, title, c_date, height, width, picture)
    Artist (ano, name, birthdate, deathdate)
    Exhibition (exno, title, desc, organizer)
    Museum (mno, name, location, URL)
    Ownership (work, owner, acquisition)
    Art_cnty (artist, country, activity)
    Ex_content (work, exhibition, comment)

### Principles: node schemas and nodes instances
The definition of a basic node schema takes the following form:

    node node-name [parameter-name, ...]
        { content-specification }
    from tables selected by condition

An instance of this schema (an actual hypertext node) is obtained as follows:

1.	select the tuples of the specified table(s) that satisfy the given condition 
2.	for each selected tuple, generate a content according to the content-specification.

For example, a node generated from the schema

    node WorksBetween[d1, d2]
       title, height, width }
    from work selected by d1 <= c_date and c_date <= d2

will contain the title, height, and width of all the works of art created between the dates d1 and d2 given as parameters. The actual content of a node instance depends of course on the parameter values and on the current database contents.

### Specifying the contents of a node

#### Content elements 
The content of a node is specified by a list of elements. An element is either, a database attribute, or a quoted string, or a number literal, or a parameter name, or an artithmetic expression. An element or a sequence of elements usually  has a markup type and attributes (an HTML or XML tag), defined with the following syntax:

    <tag attribute=expression ...>( element , ...)

This notation is an abbreviation of the standard HTML/XML notation 

    <tag attribute=value ...> element ... </tag >.

We can now refine our previous example by adding HTML tags and white spaces or texts to produce a niceer HTML document:

    node WorksBetween[d1, d2]
    		{ <p>(<b>(title), " (", c_date, ") ", height, " x ", width) }
    from work selected by d1 <= c_date and c_date <= d2

You can try compiling and instantiating this node, as indicated in section 3. The following screenshot shows the instance WorksBetween[1880, 1920] on the example database.

 
#### Tuple and non-tuple elements
While the content elements placed between { and } are generated for each selected tuple, the elements outside or enclosing the { … } are generated only once. They generally serve as titles, header, or footers that appear only once in a node. In addition, these elements may contain aggregate functions like sum(), max(), min(), count(). 

Example. The purpose of the following node schema is to display a list of artists born after a given date d.

    node mw_Artist_after[d]
      <h2>( "Artists born after ", d ) ,
      <ul>(
         {<li>(name," (born ",birthdate,") ") }
      )
    from artist
        selected by birthdate >= d order by name

An instance of this node will contain a title (the `<h2>` element) followed by an unnumbered list (`<ul>`) of artists. A typical instance of this schema (with d = 1880) looks like
 

The non-tuple elements may also contain the usual aggregate functions sum, avg, count, min, and max, applied to table attributes.

Note that if the selection expression does not yield any tuple, the node will be totally empty. Even the non-tuple elements are not generated. This property is sometimes useful when one wants to display something only if a given condition is satisfied.

#### Selection conditions
The selection condition is a boolean expression made of literal constants (character strings or numbers), attribute names, parameter names, arithmetic and logical operators, comparison operators, or function calls. The logical operators are and, or, and not. The comparison operators are: <, <=, =, >=, >, <>, like, is null, is not null. The arithmetic operators are: +, –, *, /. The main difference with SQL syntax is that strings are delimited by double quotes instead of single quotes.

Embedded queries are not allowed in conditions. However, existential conditions can be expressed with a specific syntax as we will see in section ???.

### Links
The Lazy language provides three kinds of links: the usual (reference) hypertext links, inclusion links (to build complex contents by including nodes in one another), and expand-in-place links that are inclusion links triggered by a user action. 

#### Navigation links
Any content element or list of elements can serve as the source anchor of a reference link. An expression of the form

    href target-node-name [parameter-value, ... ]( anchor-element(s) )

defines a reference link to a target node whose source anchor (the clickable text) is the anchor element(s).
Exemple. Here we have added to the mw_Artist_after schema a link to a node that shows the works of art of each artist in our. 

    node mw_Artist_after[d]
      <h2>( "Artists born after ", d ) ,
      <ul>(
         {<li>(name," (born ",birthdate,") ", 
    			href mw_Works_by_artist[ano]("works")) }
      )
    from artist
        selected by birthdate >= d order by name


The `mw_Works_by_artist` node can be defined as

	node mw_Works_by_artist[artist]
 	 {
    	<p>(<b>(title)," ",c_date, " ", support," ",
           height," x ",width
       )
 	 },
	 <p>(href mw_Artist_after[1500]("View artists born after 1500"))
  	from work selected by author = artist order by c_date

It displays the title, creation date, support, height, and width of all the works created by the artist whose number is given as parameter. After the work list it contains a link to the list of artists born after 1500.


 	  

#### Expand-in-place links
In addition to standard hyperlinks (as found in HTML) it is possible to define expand-in-place links. These links have a different behaviour: when the anchor is clicked, it is replaced, within the current page, by the referred node.
Replace the href keyword by expand href in the mw_Artist_after node schema, recompile it an try clicking on links in the instance mw_Artist_after[1860].
 

#### Inclusion links
The third kind of links is inclusion links. An inclusion link immediately includes the content of the referred link at the indicated place. An inclusion link does not have any anchor text.

Replace
     href mw_Works_by_artist[ano] (name)
by 
     include mw_Works_by_artist[ano]

in the node schema and recompile it. The node mw_Artist_after[1880] should now look like this 

Inclusion and expand-in-place links are powerful mechanisms to build nodes with rich, heterogeneous, and adaptive contents. Indeed, inclusion and expand-in-place form the basic construct to jump out of the “relational box”, i.e. to build data presentation that don’t look like tables or list of record. 
In fact, with inclusions it is possible, in most cases, to avoid join expressions in the selection of expressions of the node schemas.

### Examples
The following node schema presents information about a work of art. It uses a one-row and two-column table. The first column (td) presents textual information and the second one displays a picture of the work. The picture's URL is stored in the database attribute picture, note how this attribute is used to give its value to the "src" attribute of the "img" element.

This node is based on two tables: work and artist because we want to display the author's name, which is not in work. So we have to join the two tables with the condition work.author = artist.ano
In order to show the name of the work's owner we employ another technique, which consists in including the mw_Owned node (described below).

    node mw_Work[id]
      {
      <table>(
        <tr>(
          <td>(
            <h2>(title), <p>(c_date),
            <p>(href mw_Artist[ano] (name)), 
            <p>(support," ",height," x ",width),
            <p>(include mw_Owned[wno], ", " , acquired ) ,
            <p>(href mw_Works_by_artist[ano] ("Works") , " by " , name)
          ),
          <td>(
            <p>(<img width="200" src=picture>())
          )
        )
      ) ,
      <hr>() ,
      href mw_upd_Work[id]("Update") , " this description"
      }
      from work, artist
        selected by work.author = artist.ano and wno = id

The following node is simply here to display the name of a museum whose number is given as parameter. Its purpose is to replace a numeric value (here the museum no.) by a more explicit one. This node is used by mw_Work.

    node mw_Owned[w]
      href mw_Museum[museum](name)
      from ownership, museum
      selected by work = w and museum = mno

### More details on the evaluation of tuple and non-tuple elements

#### Dependency on the DBMS
The node compiler translates Lazy expressions into SQL statements that are directly executable by the node server. Since the semantics of SQL operators and functions may vary from DBMS to DBMS (in fact SQL is only partially standardized in this respect), the instantiation of a Lazy node may yield different contents, depending on the underlying DBMS. In particular, some DBMS's try to convert strings to numbers when they appear as argument to arithmetic operators, while others consider this as an error, or apply string operations.
HTML or XML symbols in attribute values

It may happen that some attribute contains a value that have a special meaning when interpreted as HTML or XML texts. For instance, if the attribute condition contains the value "It is necessary that b<a before calling …", when displayed by a standard HTML browser it could appear as "It is necessary that b" because <a is considered as the beginning of a <a> tag.
To prevent attribute value from being interpreted as HTML or XML codes, the "potentially dangerous" characters must be replaced by their explicit representation: &lt; for < and &amp; for &. This can be done with the (almost) standard replace function, as in REPLACE(REPLACE(condition,  "&", "&amp;"), "<", "&lt;"),
This replacement is not automatically carried out by Lazy because attributes may intentionally contain HTML tags. For instance, if the attribute is intended to store some part of a Web page.

### Conditions and embedded queries
Embedded queries are not allowed in conditions. However, existential conditions can be expressed with the following syntax
exists (table : condition)
This expression is true if there is at least one tuple in table that satisfies the given condition. It corresponds to the SQL expression exists (select * from table where condition) For example, the following node schema generates node instances that contain all the artists who produced at least one work before the given date d.

	node ArtistsWithWorksBefore[d]
		{ <p>(name) }
	from artist
		selected by exists( work : author=artist.ano and c_date < d) 

The existential expression can also comprise several variables. An expression of the form exists (table1 var1, …, tablen : varn: condition) is true if there exist tuples var1 in table1 , …,, varn in tablen, that make condition true. 
One can express universal conditions with expressions of the form
forall (table : condition1 => condition2)
This expression is true if all the tuples in table that satisfy condition1 also satisfy condition2. It corresponds to the SQL expression not exists (select * from table where condition1 and not (condition2)). The multi-table form is
forall (table1 var1, …, tablen : varn: condition1  => condition2)
which is true if all the tuples var1, …, varn in table1 × … × tablen that satisfy condition1 also satisfy condition2.

### More details on links
#### Generated URLs
Normally URLs are automatically generated by the Lazy system when you write an href statement. However, if you want to refer to a Lazy node from a "standard" HTML page, or directly by entering a URL in the address field of the browser, you must use the following URL scheme:

http://hostname:port/lazy/ns?a=node_name&u=parameter1&u=parameter2&u=...

(the standard port used by the tomcat server is 8080)

For example, to open the node mw_Artist_after[1880] on the local machine you must open http://127.0.0.1:8080/lazy/ns?a=mw_Artist_after_2&u=1880
