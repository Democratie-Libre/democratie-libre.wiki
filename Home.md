# DISCUSSIONS
Discussions between users are managed with the help of two main classes : PublicDiscussion and PrivateDiscussion. Those two classes inherit from an abstract class AbstractDiscussion that contains the common methods and arguments of those two (like $title, $posts, $unreaders ...)

The discussions are filled with posts (Post class).

## Public discussions
Anyone (even not logged) can read the public discussions.

They are divided in 4 types :
* Global discussions : accessible through the global room. Their matter is completely free.
* Theme discussions : discussions associated to a particular theme. Accessible through any theme view.
* Proposal discussions : discussions associated to a particular proposal. Accessible through any proposal view.
* Article discussions : discussions associated to a particular article. Accessible through any article view.

The $type argument of a public discussion permits to discriminate between them.

A public discussion has also a $followers argument that registers the users who follow the discussion. If a user follows a public discussion he can access it directly through his account.

All the actions on a public discussion are in the PublicDiscussionController.
