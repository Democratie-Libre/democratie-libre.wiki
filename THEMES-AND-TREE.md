A theme represents a political domain. The set of all the themes should implement a full partition of the political domain. This partition and the hierarchy relations between the themes is called the tree.

The themes are supposed to give a proper way to classify the proposals written by the users. Every published proposal is classified in a theme.

The themes are managed by the general administration of the website.

The themes are implemented with the Theme class. Its main arguments are
* $title : unicity not required
* $abstract
* $children: represents the descendant themes
* $proposals : an array which contains the proposals associated to the theme
* $file : image associated to the theme
* $discussions which represents the public discussions about the theme.

Some other arguments are used to manage the hierarchy relation (Gedmo annotations).

The tree architecture is implemented using [DoctrineExtensions](https://github.com/Atlantic18/DoctrineExtensions/blob/v2.4.x/doc/tree.md).

## ROOTS

The themes that have no parent ($parent = null) form the basis of the tree. They are called roots.

## Creation

The themes are created by the general administrator of the website.

Roots are created through the tree view.

A child of a theme can be created through the view of each theme.

## Modification

Any logged user can add a proposal or a discussion to a theme.

## Administration

The general administrator can edit the themes (modify the title, the image associated, the abstract) and displace them in the tree.

He can also add a child to an existing theme.

## Suppression

The suppression of a theme is possible for the general administrator only if the theme does not contain any proposal. It has to displace the proposals somewhere else in the tree before the suppression.

If a theme is suppressed, all the discussions associated will be suppressed from the database.

If the theme has some children, they will be reparented: if the suppressed theme had some parent, it will become the parent of the children. If the suppressed theme was a root, all its children will become some roots.