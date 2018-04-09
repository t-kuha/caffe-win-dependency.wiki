- Make sure to have "perl" & "sed" in your Path

- Configure using CMake

- Build as-is

- Open Visual Studio GUI
  - Build as-is

  - Then, in the project "libopenblas":
    - In "General", change _".dll"_ -> _".lib_"
    - In "General", change target extension ".dll" -> ".lib"

  - Build the project again

- Copy files manualy
  - 