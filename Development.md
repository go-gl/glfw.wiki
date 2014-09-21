## Updating GLFW C source

The following steps can be used to update the GLFW C source.

```bash
rm -rf ./glfw/
git clone --depth 1 --branch master https://github.com/glfw/glfw.git
cd ./glfw/
git rev-parse HEAD > ../GLFW_C_REVISION.txt
```
