<div align="center">
  <img src="./banner.svg" width="100%" alt="Main Banner" />
</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=%3E+Initializing+C%2B%2B+environment...;%3E+Writing+clean+code+%26+solving+problems;%3E+Always+building+new+projects" alt="Typing SVG" />
</div>

<br/>

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Dev {
    std::string username = "ls-dev-cpp";
    std::string location = "Argentina";
    std::vector<std::string> focus = {"C++", "Problem Solving", "Software Engineering"};
    bool openToWork = true;
};

int main() {
    Dev me;
    std::cout << "Hello, world! I'm " << me.username << "\n";
    return 0;
}
