##Active Links
###Principle
An active link is a reference link (href) that triggers a relational database action when clicked. In addition to usual elements, the source anchor of an active link may have one or more attribute setting elements and it must have exactly one action element. The general syntax of an active link is

    active href node_name[parameters] (standard-or-attribute-setting-or-action-elements )

An attribute setting element takes the form

    set attribut_name = expression

and an action element takes one of the following forms:

    on "button-label" do insert table-name 
    on "button-label" do delete table-name[key-attributes] 
    on "button-label" do update table-name[key-attributes]

Example. The following node has an active link to insert a new tuple in table T and then jump to node m. This link will appear as a button labelled "insertion".

    node aNewT [p1, p2]
	"If you click the following link, it will insert (", 
	p1, ", " p2, ") into T ", 
	active href m (
		set A=p1, set B=p2,
		on "Insertion" do insert T
	)

### Syntax and semantics of the actions
Each link action corresponds to a SQL statement on the underlying database. The following paragraphs show what SQL statements are actually executed by the different types of actions.
Insertion
An active link of the form

    active href N[…] (
    set A1 = e1, …, set An = en, 
    on "b" do insert T
    	)

will execute the SQL statement 

    insert into T(A1, …, An) values(e1, …, en). 

Deletion
An active link of the form

    active href N[…] (
    … 
    on "b" do delete T [K1=e1, …, Kn=em]
	)

will execute the statement 

    delete from T where K1=e1 and … and Kn=em

There is also an abbreviated form of the delete action

    delete T[K1, …, Kn]

is an abbreviation for 

    delete T[K1=K1, …, Kn=Kn]

It is used in the (frequent) case when the key value expressions are simply the attribute values of the displayed tuple. As in the following example:

    node deleteAnyWork
	<table>(
	{ <tr>( <td bgcolor="orange">(title),
			 <td>(active href deleteAnyWork (
				on "delete" do delete Work[wno] )
			 )
		  )
	}
	)
    from Work


An instance of this node will look like this:

 

Update
An active link of the form 

    active href N[…] (
	set A1 = e1, …, set An = en, 
	on "b" do update T [K1=f1, …, Kn=fm]
	)

will execute the SQL statement 

    update T set A1 = e1, …, An = en where K1=f1, …, Kn=fm

The abbreviated form update T[K1, …, Kn] means update T[K1=K1, …, Kn=Kn]

Examples of active links are given in the next subsection.

Remark. The set elements must not be confused with assignment statements. The effect of a set takes place only after the corresponding active link has been followed (by clicking the button. Thus, elements like

    set name = "Zorro", "The name is", name

Will display the value of the name attribute of the currently selected tuple, not "Zorro". More on this in section 5.6.

### A Remark about access rights
A use can execute a database action only if he or she has the required access rights. The user must have a role R that can access the database table of the active link. See section 8.

##	Inputting Values with Active Links
#### Input Elements
Active links are also the standard way to input values to the database. For this, we use attribute setting elements with input expressions. An input element takes the form:

    set attribute-name = expression 
				| textfield(width) 
				| textfield(width, initial-value) 
				| textarea(nb-lines, width) 
				| textarea(nb-line, width, initial-value) 
				| select(expression_list | include node_ref) 
				| free( element )

Attribute-name must refer to an attribute of the table mentioned in the action element.

A node to create a new artist

    node mw_new_Artist
    <h2>("Adding a new artist") ,
    active href mw_Artist_index (
     <p>("Unique identifier: " , set ano = textfield(10) , 
			" (a number)") ,
     <p>("Name: ", set name = textfield(60) ),
     <p>("Birthdate: ", set birthdate = textfield(10)),
     <p>("Deathdate: ", set deathdate = textfield(10)),
     on "Add" do insert artist
  )

Although this node will act on the "artist" table, by inserting a new tuple, its content does not depend on any particular table. When generated, this node displays the heading text, four input fields (for ano, name, birthdate, and deathdate), and an"Add" button. When the user clicks on on"Add", the system takes the input values to form a new tuple, inserts this tuple into the artist table and then jumps to the node mw_Artist_index. It is not mandatory to define all the table’s attributes to insert a new tuple, only those that are either part of the primary key or not “nullable” are required.

The following node enables the user to change the name of a given artist.

    node mw_upd_name_Artist[w]
      <h2>("Changing the name of artist no. ", w) ,
      active href mw_Artist[w] (
         <p>("Name: ", set name = textfield(60, name) ),
         on "Update" do update artist[ano]
      ) ,
      href mw_Artist[w] ("Don’t change")
      from artist selected by ano=w

This one adds 5 to the birth date of an artist (very useful indeed!).

    node mw_add5_Artist[w]
      <p>("Click on the \"Plus 5\" button to add 5 years to the birth date of " , name ) ,
      active href mw_Artist[w] (
         set birthdate = birthdate + 5 ,
         on " Plus 5" do update artist[ano]
      )
      from artist selected by ano=w

#### Using the Input Values as Parameters

The input values can be used as parameters to the destination node. For instance, the following node reads attribute values for a new artist, creates a tuple when the button is clicked, and then jump to a node that displays the newly created artist.

    node mw_new_Artist_2
      <h2>("Adding a new artist") ,
      active href mw_Artist[ ! ano ]
         <p>("Unique identifier: " , set ano = textfield(10) , " (a number)") ,
         <p>("Name: ", set name = textfield(60) ),
         <p>("Birthdate: ", set birthdate = textfield(10)),
         <p>("Deathdate: ", set deathdate = textfield(10)),
         on "Add" do insert artist
      )


When the "Add" button is clicked, it inserts a new tuple into artist and then jumps to the node mw_Artist[!ano]. The ! ano notation indicates that the value given to the ano attribute in the set ano = textfield(10) element must serve as parameter to instantiate mw_Artist. In this case, it will jump to the node that displays the artist with the number we just entered.

The special action "navigate" has no effect on the database, it simply navigate to the referred node. This is useful to let the user enter variable values or parameter values.

## Active Nodes
Active nodes offer yet another means to update the database when navigating a hypertext view. An active node is a normal node that is equipped with a list of "pre-actions". These are database actions that are executed just before the instantiation of a node. The syntax for pre-actions is:

	node N[parameters]
		...
	from ...
		selected by ...
		order by ...
		on open { action , ... }

Actions can be either insertions, deletions, or updates expressed with the following syntax:
Insertion

	insert tablename [ attribute1 : value1, ..., attributen : valuen]

it corresponds to the SQL statement 

    insert into tablename(attribute1, ..., attribute) values(value1, ..., valuen)

Deletion

    delete tablename ( condition )

corresponds to the SQL statement 

    delete from tablename where condition.

Update

    update tablename ( conditions) set [attribute1 : value1, …, attributen : valuen]

corresponds to the SQL statement 

    update tablename set attribute1 = value1, …, attributen = valuen where condition.

Pre-actions are particularly useful when updating the database requires several actions on different tables. In addition, these actions can act on the database "behind the scene", without the user even noticing that his or her navigation did something on the database. For instance, to log the accesses to a particular node, we could write the following node:

    node record_access[par]
	// no contents
    on open {
	insert rec_table[time: sysdate /* for Oracle */, what: par]
    }

Then in another node :

    node W ...
	include record_access["access to node W"]
	...
