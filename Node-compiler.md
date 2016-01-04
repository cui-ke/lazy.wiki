# Using the Node Compiler
The node compiler checks the syntax of a node schema and translates it into a form that is directly executable by the node server. It can be used either from the Lazy interactive development environment, or in batch mode from a terminal/command window. 

The following paragraphs show how to define and compile a new node for the virtual museum example, both interactively and in batch.

## 1 With the interactive development environment
The interactive development environment can be reached from the Lazy start page (http://127.0.0.01:8080/lazy) by following the Lazy Administration link. The Lazy administration page has links to projects, users, database connections, etc. 

Navigate to the Projects page to see all the currently defined projects. At this point the Lazy server may ask for a username and password, by default user ADMIN has password x. 

 

To define a new node in the virtual museum, follow the Nodes link of the MW project. It leads to the list of node schemas of the MW project. 

 

Click the New Node link to create a new node, this opens a node input page. In the text field type the following node schema text:

    node myNode
	<h2>("My Artist Index") ,
	{
		<p>(name," (", birthdate,"-", deathdate , ")" )
	} 
	from artist

 

Click the Compile button to save and compile the node and return to the list of node schemas.
Now there is a myNode line in the node list with either a red or green ball. The red ball indicates a compilation error. In this case click the pencil icon to edit the node. Once the ball is green click the Instantiate link 

 

and the the Open button to generate a Web page from this new schema.

 
## 2	In batch mode
Create a new text file (say myNode.lzy) with the following content :

    define
    project MW
	node myNode
	<h2>("My Artist Index") ,
	{
		<p>(name," (", birthdate,"-", deathdate , ")" )
	} 
	from artist
    end

A source file must begin with ’define’ and end with ’end’, it may contain one or more node schemas. The ’project MW’ statement indicates that this node belongs to the MW project. 

Open a new terminal/command window and make sure the environment variables are correctly set and that the lazyenv script has been executed (as indicated in the installation instructions under "Start the node server"). In necessary, start the database server and the node server (the node compiler stores the compilation result (an executable form of the node schema) into the database).

Compile and install your node schema by typing (Unix or Windows)

    lc myNode.lzy 

Once you get an error free compilation, instantiate a node by sending the following URL to the node server: http://127.0.0.1:8080/lazy/ns?a=myNode. It should display a list of artists together with their birthdate and deathdate.
The LAZY system is a dynamic system, once a node definition has been modified and recompiled, the new version is immediately available to the clients (there is no site generation phase). Try modifying myNode, recompiling it and reloading the corresponding page into your browser.

IMPORTANT NOTE. To speed up complex node generation, the Lazy node server maintains a server-side node cache. When a node schema is recompiled all its instances must be erased from the cache. However, in the current version, the batch compiler does not clear the cache. This must be done manually from the Lazy administration page by clicking the Clear node cache link.
