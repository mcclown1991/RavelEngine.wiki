public void **SetActive**(bool **isactive**);

# Parameters
* isactive - Activate or deactivate the object

# Description
Activates/Deactivates the GameObject.

Note that a GameObject may be inactive because a parent is not active. In that case, calling SetActive() will not activate it. Making a GameObject inactive will disable every component, turning off any attached components.