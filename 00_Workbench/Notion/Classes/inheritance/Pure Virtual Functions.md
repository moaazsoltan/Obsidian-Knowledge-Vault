---
notion-id: 16974275-8ce5-8143-8965-d3a4a50c270f
modified: 2025-12-19 20:41:37
---
> [!tip] 💡
> This means a parent class has methods without a definition / interface that are designed to be defined in subclasses. Sort of like abstract functions in python, I reckon?

```c++
#include <string>
#include <iostream>

class Printable {
public:
// Pure virtual Function for this class
	virtual std::string GetClassName() = 0;
};

class Entity: public Printable {
public:
	virtual std::string GetName() { return "Entity"; };
	std::string GetClassName() override{ return "Entity"; }
};


class Player : public Entity {
private:
	std::string m_Name;
public:
	Player(const std::string & name) 
		: m_Name(name){}

	std::string GetName() override { return m_Name; }
// overriding the pure virtual function for this subclass
	std::string GetClassName() override { return "Player"; }

		
};

void PrintName(Entity* entity) {
	std::cout << entity->GetName() << std::endl;
}

void GetClass(Printable* obj) {
	std::cout << obj->GetClassName() << std::endl;
}

int main() {
	Entity* e = new Entity();
	Player* p = new Player("Alex");
	GetClass(e);
	GetClass(p);

}
```