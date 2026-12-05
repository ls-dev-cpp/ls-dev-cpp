<div align="center">
  <img src="./banner.svg" width="100%" alt="Main Banner" />
</div>


```cpp
#include <iostream>
#include <string>
#include <vector>

struct Dev {
    std::string username = "ls-dev-cpp";
    std::vector<std::string> focus = {"C++"};
};

int main() {
    Dev me;
    std::cout << "Hello, world! I'm " << me.username << "\n";
    return 0;
}
