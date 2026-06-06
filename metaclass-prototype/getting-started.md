# 🚀 Getting Started with metaclass-prototype

> **Cross-language reference implementation** — 六种语言的 Metaclass 参考实现快速入门。

[![C++](https://img.shields.io/badge/C++-00599C?logo=c%2B%2B&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![Swift](https://img.shields.io/badge/Swift-FA7343?logo=swift&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://github.com/Oasis-Company/metaclass-prototype)

---

## 📋 前置条件与安装 (Prerequisites & Installation)

### 通用步骤

```bash
git clone https://github.com/Oasis-Company/metaclass-prototype.git
cd metaclass-prototype
```

### 各语言环境要求

| 语言 | 前置条件 | 最低版本 | 安装命令 |
|------|---------|---------|---------|
| **C++** | GCC / Clang | C++17 | `sudo apt install g++` (Linux) / `xcode-select --install` (macOS) |
| **Java** | JDK | 17+ | [Adoptium JDK](https://adoptium.net/) |
| **Python** | Python | 3.10+ | [python.org](https://www.python.org/downloads/) |
| **Rust** | Rust toolchain | 1.70+ | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| **Swift** | Swift | 5.9+ | [swift.org](https://www.swift.org/download/) |
| **TypeScript** | Node.js + npm | Node 18+ | [nodejs.org](https://nodejs.org/) |

---

## 🌿 示例对象 (Sample Objects)

所有语言实现共享相同的对象模型定义：

### Grass (草)

| 属性 | 类型 | 说明 |
|------|------|------|
| `height` | float | 当前生长高度 |
| `color` | string | 视觉颜色 |
| `density` | int | 每单位面积的叶片数 |
| `growth` | float | 生长速率 |
| `interactions` | list | 与其他对象的交互记录 |

### Water (水)

| 属性 | 类型 | 说明 |
|------|------|------|
| `state` | enum | liquid / solid / gas |
| `temperature` | float | 当前温度 |
| `flow` | vector | 流动方向与速度 |
| `evaporation` | float | 蒸发速率 |
| `freezing` | float | 冰点 |

---

## 💻 C++ 示例

```bash
cd cpp/
g++ main.cpp grass.cpp water.cpp -o metaclass -std=c++17
./metaclass
```

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <map>

// Metaclass 基础模板
class Metaclass {
public:
    std::string name;
    std::map<std::string, std::string> properties;

    Metaclass(std::string n) : name(n) {}

    virtual void display() = 0;
    virtual ~Metaclass() = default;
};

// Grass 对象 — 通过属性组合定义
class Grass : public Metaclass {
public:
    float height;
    std::string color;
    int density;
    float growth;
    std::vector<std::string> interactions;

    Grass(float h, std::string c, int d, float g)
        : Metaclass("Grass"), height(h), color(c), density(d), growth(g) {
        properties["height"] = "float";
        properties["color"] = "string";
        properties["density"] = "int";
        properties["growth"] = "float";
    }

    void display() override {
        std::cout << "[Grass] height=" << height
                  << " color=" << color
                  << " density=" << density
                  << " growth=" << growth << std::endl;
    }

    void interact(std::string other) {
        interactions.push_back(other);
        std::cout << "[Grass] interacted with " << other << std::endl;
    }
};

// Water 对象 — 通过属性组合定义
class Water : public Metaclass {
public:
    enum State { LIQUID, SOLID, GAS };
    State state;
    float temperature;
    float flowX, flowY, flowZ;
    float evaporation;
    float freezing;

    Water(State s, float t, float fx, float fy, float fz, float evap, float frz)
        : Metaclass("Water"), state(s), temperature(t),
          flowX(fx), flowY(fy), flowZ(fz),
          evaporation(evap), freezing(frz) {}

    void display() override {
        std::cout << "[Water] state=" << (state == LIQUID ? "liquid" : "other")
                  << " temp=" << temperature
                  << " flow=(" << flowX << "," << flowY << "," << flowZ << ")"
                  << std::endl;
    }
};

int main() {
    Grass grass(0.5f, "green", 100, 0.01f);
    Water water(Water::LIQUID, 25.0f, 0.5f, 0.0f, -0.3f, 0.02f, 0.0f);

    grass.display();
    water.display();
    grass.interact("Water");

    return 0;
}
```

---

## 🐍 Python 示例

```bash
cd Python/
python main.py
```

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Tuple


class State(Enum):
    LIQUID = "liquid"
    SOLID = "solid"
    GAS = "gas"


@dataclass
class Metaclass:
    """Metaclass 基础模板 — 所有对象通过属性组合定义"""
    name: str
    properties: dict = field(default_factory=dict)

    def display(self):
        raise NotImplementedError


@dataclass
class Grass(Metaclass):
    """草对象 — 通过属性组合定义"""
    height: float = 0.0
    color: str = "green"
    density: int = 0
    growth: float = 0.0
    interactions: List[str] = field(default_factory=list)

    def __post_init__(self):
        self.name = "Grass"
        self.properties = {
            "height": "float",
            "color": "string",
            "density": "int",
            "growth": "float",
            "interactions": "list"
        }

    def display(self):
        print(f"[Grass] height={self.height} color={self.color} "
              f"density={self.density} growth={self.growth}")

    def interact(self, other: str):
        self.interactions.append(other)
        print(f"[Grass] interacted with {other}")


@dataclass
class Water(Metaclass):
    """水对象 — 通过属性组合定义"""
    state: State = State.LIQUID
    temperature: float = 25.0
    flow: Tuple[float, float, float] = (0.0, 0.0, 0.0)
    evaporation: float = 0.02
    freezing: float = 0.0

    def __post_init__(self):
        self.name = "Water"
        self.properties = {
            "state": "enum",
            "temperature": "float",
            "flow": "vector",
            "evaporation": "float",
            "freezing": "float"
        }

    def display(self):
        print(f"[Water] state={self.state.value} temp={self.temperature} "
              f"flow={self.flow}")


if __name__ == "__main__":
    grass = Grass(height=0.5, density=100, growth=0.01)
    water = Water(temperature=25.0, flow=(0.5, 0.0, -0.3))

    grass.display()
    water.display()
    grass.interact("Water")
```

---

## 🦀 Rust 示例

```bash
cd rust/
cargo run
```

```rust
use std::fmt;

/// Metaclass 基础特征 — 所有对象通过属性组合定义
trait Metaclass: fmt::Display {
    fn name(&self) -> &str;
    fn properties(&self) -> Vec<(&str, &str)>;
}

/// 草对象 — 通过属性组合定义
struct Grass {
    height: f32,
    color: String,
    density: i32,
    growth: f32,
    interactions: Vec<String>,
}

impl Grass {
    fn new(height: f32, color: &str, density: i32, growth: f32) -> Self {
        Grass {
            height,
            color: color.to_string(),
            density,
            growth,
            interactions: Vec::new(),
        }
    }

    fn interact(&mut self, other: &str) {
        self.interactions.push(other.to_string());
        println!("[Grass] interacted with {}", other);
    }
}

impl Metaclass for Grass {
    fn name(&self) -> &str { "Grass" }

    fn properties(&self) -> Vec<(&str, &str)> {
        vec![
            ("height", "float"),
            ("color", "string"),
            ("density", "int"),
            ("growth", "float"),
        ]
    }
}

impl fmt::Display for Grass {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[Grass] height={} color={} density={} growth={}",
               self.height, self.color, self.density, self.growth)
    }
}

/// 水对象 — 通过属性组合定义
#[derive(Clone, Copy)]
enum WaterState { Liquid, Solid, Gas }

struct Water {
    state: WaterState,
    temperature: f32,
    flow: (f32, f32, f32),
    evaporation: f32,
    freezing: f32,
}

impl Water {
    fn new(state: WaterState, temperature: f32, flow: (f32, f32, f32)) -> Self {
        Water {
            state,
            temperature,
            flow,
            evaporation: 0.02,
            freezing: 0.0,
        }
    }
}

impl Metaclass for Water {
    fn name(&self) -> &str { "Water" }

    fn properties(&self) -> Vec<(&str, &str)> {
        vec![
            ("state", "enum"),
            ("temperature", "float"),
            ("flow", "vector"),
            ("evaporation", "float"),
            ("freezing", "float"),
        ]
    }
}

impl fmt::Display for Water {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[Water] temp={} flow=({},{},{})",
               self.temperature, self.flow.0, self.flow.1, self.flow.2)
    }
}

fn main() {
    let mut grass = Grass::new(0.5, "green", 100, 0.01);
    let water = Water::new(WaterState::Liquid, 25.0, (0.5, 0.0, -0.3));

    println!("{}", grass);
    println!("{}", water);
    grass.interact("Water");
}
```

---

## ☕ Java 示例

```bash
cd java/
javac Metaclass.java Grass.java Water.java Main.java
java Main
```

```java
import java.util.ArrayList;
import java.util.List;

// Metaclass 基础接口
interface Metaclass {
    String getName();
    void display();
}

// Grass 对象 — 通过属性组合定义
class Grass implements Metaclass {
    private float height;
    private String color;
    private int density;
    private float growth;
    private List<String> interactions = new ArrayList<>();

    public Grass(float height, String color, int density, float growth) {
        this.height = height;
        this.color = color;
        this.density = density;
        this.growth = growth;
    }

    @Override
    public String getName() { return "Grass"; }

    @Override
    public void display() {
        System.out.printf("[Grass] height=%.1f color=%s density=%d growth=%.2f%n",
                height, color, density, growth);
    }

    public void interact(String other) {
        interactions.add(other);
        System.out.println("[Grass] interacted with " + other);
    }
}

// Water 对象 — 通过属性组合定义
enum WaterState { LIQUID, SOLID, GAS }

class Water implements Metaclass {
    private WaterState state;
    private float temperature;
    private float[] flow;
    private float evaporation;
    private float freezing;

    public Water(WaterState state, float temperature, float[] flow) {
        this.state = state;
        this.temperature = temperature;
        this.flow = flow;
        this.evaporation = 0.02f;
        this.freezing = 0.0f;
    }

    @Override
    public String getName() { return "Water"; }

    @Override
    public void display() {
        System.out.printf("[Water] state=%s temp=%.1f flow=(%.1f,%.1f,%.1f)%n",
                state, temperature, flow[0], flow[1], flow[2]);
    }
}

public class Main {
    public static void main(String[] args) {
        Grass grass = new Grass(0.5f, "green", 100, 0.01f);
        Water water = new Water(WaterState.LIQUID, 25.0f, new float[]{0.5f, 0.0f, -0.3f});

        grass.display();
        water.display();
        grass.interact("Water");
    }
}
```

---

## 🍎 Swift 示例

```bash
cd Swift/
swiftc Metaclass.swift Grass.swift Water.swift Main.swift -o metaclass
./metaclass
```

```swift
import Foundation

// Metaclass 基础协议
protocol Metaclass: CustomStringConvertible {
    var name: String { get }
    var properties: [String: String] { get }
}

// Grass 对象 — 通过属性组合定义
class Grass: Metaclass {
    var name: String = "Grass"
    var properties: [String: String] = [
        "height": "float", "color": "string",
        "density": "int", "growth": "float"
    ]

    var height: Float
    var color: String
    var density: Int
    var growth: Float
    var interactions: [String] = []

    init(height: Float, color: String, density: Int, growth: Float) {
        self.height = height
        self.color = color
        self.density = density
        self.growth = growth
    }

    func interact(with other: String) {
        interactions.append(other)
        print("[Grass] interacted with \(other)")
    }

    var description: String {
        return "[Grass] height=\(height) color=\(color) density=\(density) growth=\(growth)"
    }
}

// Water 对象 — 通过属性组合定义
enum WaterState: String { case liquid, solid, gas }

class Water: Metaclass {
    var name: String = "Water"
    var properties: [String: String] = [
        "state": "enum", "temperature": "float",
        "flow": "vector", "evaporation": "float", "freezing": "float"
    ]

    var state: WaterState
    var temperature: Float
    var flow: (x: Float, y: Float, z: Float)
    var evaporation: Float = 0.02
    var freezing: Float = 0.0

    init(state: WaterState, temperature: Float, flow: (Float, Float, Float)) {
        self.state = state
        self.temperature = temperature
        self.flow = flow
    }

    var description: String {
        return "[Water] state=\(state.rawValue) temp=\(temperature) " +
               "flow=(\(flow.x),\(flow.y),\(flow.z))"
    }
}

// Main
let grass = Grass(height: 0.5, color: "green", density: 100, growth: 0.01)
let water = Water(state: .liquid, temperature: 25.0, flow: (0.5, 0.0, -0.3))

print(grass)
print(water)
grass.interact(with: "Water")
```

---

## 📘 TypeScript 示例

```bash
cd typescript/
npm install
npm start
```

```typescript
// Metaclass 基础接口
interface Metaclass {
  name: string;
  properties: Record<string, string>;
  display(): void;
}

// Water 状态枚举
type WaterState = "liquid" | "solid" | "gas";

// Grass 对象 — 通过属性组合定义
class Grass implements Metaclass {
  name = "Grass";
  properties: Record<string, string> = {
    height: "float", color: "string",
    density: "int", growth: "float"
  };

  constructor(
    public height: number,
    public color: string,
    public density: number,
    public growth: number,
    public interactions: string[] = []
  ) {}

  display(): void {
    console.log(
      `[Grass] height=${this.height} color=${this.color} ` +
      `density=${this.density} growth=${this.growth}`
    );
  }

  interact(other: string): void {
    this.interactions.push(other);
    console.log(`[Grass] interacted with ${other}`);
  }
}

// Water 对象 — 通过属性组合定义
class Water implements Metaclass {
  name = "Water";
  properties: Record<string, string> = {
    state: "enum", temperature: "float",
    flow: "vector", evaporation: "float", freezing: "float"
  };

  constructor(
    public state: WaterState,
    public temperature: number,
    public flow: { x: number; y: number; z: number },
    public evaporation: number = 0.02,
    public freezing: number = 0.0
  ) {}

  display(): void {
    console.log(
      `[Water] state=${this.state} temp=${this.temperature} ` +
      `flow=(${this.flow.x},${this.flow.y},${this.flow.z})`
    );
  }
}

// 运行示例
const grass = new Grass(0.5, "green", 100, 0.01);
const water = new Water("liquid", 25.0, { x: 0.5, y: 0.0, z: -0.3 });

grass.display();
water.display();
grass.interact("Water");
```

---

## 📊 语言间对比表 (Language Comparison)

| 特性 | C++ | Java | Python | Rust | Swift | TypeScript |
|------|-----|------|--------|------|-------|-----------|
| **Metaclass 基础** | 抽象类 | Interface | dataclass | Trait | Protocol | Interface |
| **属性定义** | 成员变量 | 成员变量 | dataclass 字段 | struct 字段 | 存储属性 | class 属性 |
| **类型安全** | 编译时 | 编译时 | 运行时 (可选 typing) | 编译时 (严格) | 编译时 | 编译时 |
| **内存管理** | 手动 / RAII | GC | GC | 所有权系统 | ARC | GC (V8) |
| **枚举支持** | enum class | enum | Enum | enum (代数数据类型) | enum | union type |
| **模式匹配** | switch | switch | match/case | match | switch | switch |
| **默认实现** | 虚函数 | default method | 默认值 | 默认 impl | extension | class 属性 |
| **构建工具** | g++ / CMake | javac / Maven | python | cargo | swiftc / SPM | tsc / npm |
| **运行方式** | 编译为二进制 | 编译为字节码 | 解释执行 | 编译为二进制 | 编译为二进制 | 编译为 JS |
| **适用场景** | 高性能引擎 | 跨平台企业 | 快速原型 | 系统级性能 | Apple 生态 | Web / 全栈 |

### 设计模式对比

| 模式 | C++ | Java | Python | Rust | Swift | TypeScript |
|------|-----|------|--------|------|-------|-----------|
| **属性组合** | 多重继承 + CRTP | Interface 组合 | Mixin / Protocol | Trait 组合 | Protocol + Extension | Interface + Mixin |
| **对象创建** | 构造函数 | 构造函数 | `__init__` / `@dataclass` | `::new()` | `init()` | `constructor` |
| **交互记录** | `std::vector` | `ArrayList<>` | `list` | `Vec<T>` | `[String]` | `string[]` |
| **向量类型** | 自定义 struct | `float[]` | `Tuple[float, ...]` | `(f32, f32, f32)` | `(Float, Float, Float)` | `{x, y, z}` |

---

## 📚 下一步 (Next Steps)

- 📖 阅读完整的 [README](README.md) 了解项目概览
- 🧬 查看 [Metaclass](../Metaclass/) 了解理论协议规范
- 🎮 配置 [AMAR-Engine](../AMAR-Engine/) 进行引擎集成
- 🔬 为新语言贡献实现 — 提交 PR 到 [GitHub](https://github.com/Oasis-Company/metaclass-prototype)
