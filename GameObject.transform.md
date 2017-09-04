public [GameObject](https://github.com/mcclown1991/RavelEngine/wiki/GameObject)->transform;

public Transform transform;

# Description
The [Transform](https://github.com/mcclown1991/RavelEngine/wiki/GameObject) attached to this GameObject.

    Factory::pGOC& m_Ben = factory()->CreateGameObject("Ben");  
    m_Ben->transform->SetPosition(Vector2(1, 1));