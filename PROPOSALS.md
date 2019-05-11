A proposal represents a political project. It is necessarily classified in a theme.

The proposals are implemented with the Proposal class. Its main arguments are:

* $title (unique ?)
* $abstract : a short description of 400 characters maximum
* $motivation : a complete description of the motives
* $articles : a proposal, as a standard law, is composed of articles, which are implemented by the Article class.
* $theme : the theme it is classified in
* $author : the author of the proposal and its administrator
* $supporters : the users that support the proposal
* $opponents : the users that claim to be opposed to the proposal
* $versioning : an array of the versions of the proposal (ProposalVersion entity) since its first publication. Each time the author modifies the proposal, a new ProposalVersion is created. A ProposalVersion entity represents a snapshot of the proposal at a given time
* $discussions : the public discussions associated to the proposal

## Creation 

Any logged user can create a proposal through a theme view. The proposal will then be classified in this theme and publicly visible.

## 