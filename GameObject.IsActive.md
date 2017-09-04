[GameObject](https://github.com/mcclown1991/RavelEngine/wiki/GameObject)->IsActive;

public bool IsActive;

# Description
The local active state of the GameObject.

This returns the local active state of this GameObject. Note that a GameObject may be inactive because a parent is not active, even if this returns true.