<div align="center">
  <img src="./banner.svg" width="100%" alt="Banner Principal" />
</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=%3E+Inicializando+entorno+C%2B%2B...;%3E+Escribiendo+c%C3%B3digo+y+resolviendo+problemas;%3E+Siempre+sumando+proyectos+nuevos" alt="Typing SVG" />
</div>

<br/>

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Dev {
    std::string user = "ls-dev-cpp";
    std::string country = "Argentina";
    std::vector<std::string> focus = {"C++", "Logica", "Proyectos"};
    bool ready = true;
};

int main() {
    Dev me;
    std::cout << "Hola, soy " << me.user << "\n";
    return 0;
}
