**Models** are Java objects that represent the data pulled from The Blue Alliance's servers. They make the
data a lot more accessible and easy to sort through. As mentioned on the previous page, there are six main models: **Team**, **Event**, **Match**, **Award**, **Media**, and **Robot**. When data is pulled, each one will contain all the information that was pulled from The Blue Alliance.

Take a look at the models: [https://github.com/techguy9984/TBA-API/tree/master/TBA-API/src/com/cpjd/models](https://github.com/techguy9984/TBA-API/tree/master/TBA-API/src/com/cpjd/models).

For example, the **Event** model contains a variable called **name**. 
This value stores the name of the event that was pulled. It can
be accessed like such:  
`Event e = // some event pull code, we'll get to this later`  
`System.out.println(e.name);`

All variables can be accessed using this method. The important thing to remember is, the models don't have get methods, just use the general format: _model.variable_.

There are several other models that are returned for a few methods, such as the **Ranking** model. They all use the same design pattern, so data accessing is the same across the board.