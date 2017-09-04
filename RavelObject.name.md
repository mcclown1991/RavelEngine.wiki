[RavelObject](https://github.com/mcclown1991/RavelEngine/wiki/RavelObject)->name

public std::string name

# Description
The name of the object

    //Creates a gameobject with name Ben  
    Factory::pGOC& m_Ben = factory()->CreateGameObject("Ben");  
    //display the name of gameobject  
    std::cout << m_Ben->name << std::endl;