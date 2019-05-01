A theme represents a political domain. The set of all the themes should implement a full partition of the political domain. This partition and the hierarchy relations between the themes is called the tree.

The themes are supposed to give a proper way to classify the proposals written by the users. Every published proposal is classified in a theme.

The themes are managed by the general administration of the website.

The themes are implemented with the Theme class. Its main arguments are a $title, an $abstract, $children which represents the descendant themes, $proposals which contains the proposals associated to the theme, $file which is the image associated to the theme, and $discussions which represents the discussions associated to it.

?? Some other arguments are used to manage the hierarchy relation (Gedmo annotations).

# ROOTS

The themes that have no parent form the basis of the tree. They are called roots.