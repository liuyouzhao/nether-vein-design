# Party

A Party is a group of characters. It has at most one living playable character
and any number of followers. It also has a stash.

Characters and Parties are not bound to a game. A Party can enter every game,
and its stash is the chest in the camp of every game.

## Members

- A Party without a living playable character cannot enter a game.
- The player can move every living character to another Party. The character
  takes all of its items along.
- When a playable character moves to a Party that already has a living playable
  one, it becomes non-playable.
- When a Party has no living playable character, the player can make one of its
  living followers playable.
- A new playable character starts with a new Party.

## Death

Death is permanent for every character. The other members stay in the Party,
and the dead stay in its list, marked as dead. A Party is alive while at least
one member lives.

| Who dies | Body and items |
| --- | --- |
| The playable character, while another member lives | The survivors bring the items to the stash. The body disappears |
| A follower | The body stays where it died, with its items |
| The last living member | All bodies that are still there stay, with their items |

- When the playable character dies, the current game session ends.
- Every character of every Party can take the items from a body in that game.
  They always take all of them, even if they become Overweighted.
- When the items are gone, the body disappears. The blood on the ground stays,
  and a grave of the character appears beside the camp.
