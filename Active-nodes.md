## Active Nodes
Active nodes offer yet another means to update the database when navigating a hypertext view. An active node is a normal node that is equipped with a list of "pre-actions". These are database actions that are executed just before the instantiation of a node. The syntax for pre-actions is:

	node N[parameters]
          on open { action , ... }
          ... rest of the node ...
		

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

Because the 'on open' actions are executed _before_ the node instantiation, the expressions that appear in pre-actions may refer to the node parameter but they may not refer to the attributes of the node's 'from' tables. 

Pre-actions are particularly useful when updating the database requires several actions on different tables. In addition, these actions can act on the database "behind the scene", without the user even noticing that his or her navigation did something on the database. For instance, to log the accesses to a particular node, we could write the following node:

    node record_access[par]
    on open {
	insert rec_table[time: sysdate /* for Oracle */, what: par]
        // no contents
    }

Then in another node :

    node W ...
	include record_access["access to node W"]
	...
