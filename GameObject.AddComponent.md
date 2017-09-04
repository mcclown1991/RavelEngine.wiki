public T* **AddComponent**();

# Description
Generic Version. Adds a component of Type T to the game object.

    Factory::pGOC& m_Ben = factory()->CreateGameObject("Ben");  
    Sprite2D* sprite = m_Ben->AddComponent<Sprite2D>();