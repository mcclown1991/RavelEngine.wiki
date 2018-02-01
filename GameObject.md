Inherits from : [RavelObject](https://github.com/mcclown1991/RavelEngine/wiki/RavelObject)

# Description
Base class for all entities in RavelEngine scenes.

## Variables
* [IsActive](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.IsActive) - Is the GameObject active in the scene?
* [transform](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.transform) - The Transform attached to this GameObject.

## Public Functions
* [SetActive](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.SetActive) - Activates/Deactivates the GameObject.
* [AddParent](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.AddParent) - Add this GameObject to be a child of another GameObject.
* [AddComponent](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.AddComponent) - Adds a component class named className to the game object.
* [GetComponent](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.GetComponent) - Returns the component of Type type if the game object has one attached.
* [GetComponents](https://github.com/mcclown1991/RavelEngine/wiki/GameObject.GetComponents) - Returns a list of components of Type type if the game object has one attached.
* GetComponentWithTag - Returns the component of Tag tag if the game object has one attached.

## Types
* ComponentList

## Inherited members
### Variables
* [name](https://github.com/mcclown1991/RavelEngine/wiki/RavelObject.name) - The name of the object.

### Public Functions
* [GetInstanceID](https://github.com/mcclown1991/RavelEngine/wiki/RavelObject.GetInstanceID) - Returns the instance id of the object.