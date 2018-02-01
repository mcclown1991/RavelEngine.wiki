public Component* **AddComponent**(std::string const& tag);  
public T* **AddComponent**();

# Description
Takes in the tag of the component and adds it to the game object. Requires casting to desired type.

    Factory::pGOC& m_Ben = factory()->CreateGameObject("Ben");  
    Sprite2D* sprite = dynamic_cast<Sprite2D*>(m_Ben->AddComponent("Sprite2D"));

Generic Version. Adds a component of Type T to the game object.

    Factory::pGOC& m_Ben = factory()->CreateGameObject("Ben");  
    Sprite2D* sprite = m_Ben->AddComponent<Sprite2D>();