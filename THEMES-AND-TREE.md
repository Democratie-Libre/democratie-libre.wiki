The themes are supposed to give a proper way to classify the proposals written by the users. They should implement a full partition of the political domain in our case.

The set of all the themes and their hierarchy relations is called the tree.

The themes are managed by the general administration of the website.

The themes are implemented with the Theme class. Its main arguments are a $title, an $abstract, $children which represents the descendant themes, $proposals which contains the proposals associated to the theme, $file which is the image associated to the theme, and $discussions which represents the discussions associated to it.

?? Some other arguments are used to manage the hierarchy relation (Gedmo annotations).