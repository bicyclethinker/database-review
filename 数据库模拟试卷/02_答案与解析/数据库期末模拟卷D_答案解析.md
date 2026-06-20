# 数据库期末模拟卷D 答案解析

---

## 一、选择题（10×1.5分=15分）

| 题号 | 答案 | 解析 |
|:--:|:--:|------|
| 1 | B | 外模式也称**子模式**或**用户视图**，描述用户看到的局部数据逻辑结构。 |
| 2 | B | 当存储结构改变时，修改**模式—内模式映像**可使模式不变，实现物理数据独立性。 |
| 3 | A | 自然连接(⋈)基于所有同名属性做等值比较，并自动去掉重复属性列。等值连接不自动去重。 |
| 4 | B | GROUP BY将查询结果按指定列分组，每个组应用聚合函数计算。 |
| 5 | C | FOREIGN KEY ... REFERENCES 用于定义外码约束。 |
| 6 | C | **审计(Audit)**记录用户对数据库的所有操作，用于事后安全分析。 |
| 7 | C | X→Y且Y→Z（Y-/->X），根据定义这是**传递函数依赖**（X通过Y传递决定Z）。 |
| 8 | B | 事务内部故障：事务未到达COMMIT就被终止，恢复策略是**UNDO（撤销）**。 |
| 9 | D | **串行执行**天然保证隔离性，各事务互不干扰。 |
| 10 | B | 两段锁协议的**扩展阶段**只能申请锁、不能释放任何锁。收缩阶段只能释放锁、不能申请锁。 |

### 考点与难度
| 题号 | 章节 | 考点 | 难度 |
|:--:|------|------|:--:|
| 1 | 第1章 | 外模式 | 基础 |
| 2 | 第1章 | 物理数据独立性 | 基础 |
| 3 | 第2章 | 自然连接vs等值连接 | 基础 |
| 4 | 第3章 | GROUP BY | 基础 |
| 5 | 第3章 | FOREIGN KEY | 基础 |
| 6 | 第4章 | 审计 | 基础 |
| 7 | 第6章 | 传递函数依赖 | 中等 |
| 8 | 第10章 | 事务故障恢复 | 基础 |
| 9 | 第11章 | 串行执行与隔离性 | 基础 |
| 10 | 第11章 | 两段锁协议阶段 | 中等 |

---

## 二、简答与概念辨析题（2小题，共10分）

### 第1题（5分）

**答案：**

| 层次 | 定义 | 作用 |
|------|------|------|
| **外模式** | 也称子模式/用户视图，描述局部数据的逻辑结构 | 面向用户，隐藏无关数据，提供安全视图 |
| **模式** | 也称概念模式/逻辑模式，描述全体数据的整体逻辑结构 | 定义所有数据及其联系，是数据库的逻辑框架 |
| **内模式** | 也称存储模式，描述数据的物理存储结构和存取方法 | 管理数据在介质上的实际存储方式 |

三者关系：一个数据库只有一个模式和一个内模式，但可以有多个外模式（对应不同用户组）。

**评分标准：**
- 三个模式定义各1分：3分
- 三者关系说明：1分
- 表述清晰完整：1分

**考点：** 第1章 — 三级模式结构 | **难度：** 基础

---

### 第2题（5分）

**答案：**

| 完整性类型 | 含义 | CREATE TABLE示例 |
|-----------|------|-----------------|
| **实体完整性** | 主码不能取空值(NULL) | `Sno CHAR(8) PRIMARY KEY` |
| **参照完整性** | 外码值必须等于被引用表的主码值或全为空 | `FOREIGN KEY (Sno) REFERENCES Student(Sno)` |
| **用户定义完整性** | 应用特定的语义约束 | `CHECK (Grade >= 0 AND Grade <= 100)` |

**评分标准：**
- 三类完整性各1分（定义+示例）：3分
- 每种至少一个正确的SQL示例：2分

**考点：** 第5章 — 数据库完整性 | **难度：** 基础

---

## 三、关系代数题（4小题，共15分）

### 第1题（3分）
$$\pi_{Sno, Cno}(\sigma_{Grade \text{ IS NULL}}(SC))$$

**注意：** 关系代数中NULL判断一般写作 IS NULL。

**评分标准：** 选择NULL条件(2分)、投影正确(1分)

---

### 第2题（4分）
$$\pi_{SC2.Sno}(\pi_{Cno}(\sigma_{Sno='20180001'}(SC)) \bowtie_{SC.Cno=SC2.Cno} \rho_{SC2}(SC)) - \{\text{'20180001'}\}$$

或：
$$\pi_{Sno}(\sigma_{Sno \neq '20180001'}(SC \bowtie \pi_{Cno}(\sigma_{Sno='20180001'}(SC))))$$

**评分标准：** 获取20180001的课程(2分)、与学生选课连接(1分)、排除本人(1分)

---

### 第3题（4分）
$$\pi_{Sno, Sname}(Student) - \pi_{Sno, Sname}(Student \bowtie \sigma_{Cno='81001'}(SC))$$

**评分标准：** 全量学生(1分)、选了81001的学生(1分)、差运算(1分)、整体正确(1分)

---

### 第4题（4分）
$$\pi_{Sno, Cno}(SC) \div \pi_{Cno}(Course)$$

**语义：** 找出其选课集合包含所有课程的学号。

**评分标准：** 被除数(SC的Sno,Cno投影)(2分)、除数(全部Cno)(1分)、除运算符号(1分)

**考点：** 第2章 — 除运算 | **难度：** 较难

---

## 四、SQL综合题（6小题，共29分）

### 第1题（4分）— ALTER TABLE

```sql
ALTER TABLE Student ALTER COLUMN Smajor SET NOT NULL;
ALTER TABLE SC ADD CONSTRAINT CK_Grade CHECK (Grade >= 0 AND Grade <= 100);
```

**说明：** 不同DBMS语法略有差异。部分系统使用`ALTER TABLE Student MODIFY Smajor CHAR(20) NOT NULL;`

**评分标准：**
- ALTER TABLE Smajor NOT NULL正确：2分
- CHECK约束正确：2分

---

### 第2题（5分）— 多字段GROUP BY

```sql
SELECT Sno, Semester, COUNT(*) AS CourseCount, AVG(Grade) AS AvgGrade
FROM SC
GROUP BY Sno, Semester
ORDER BY Sno, Semester;
```

**评分标准：**
- GROUP BY两字段正确：2分
- COUNT和AVG正确：1分
- SELECT字段正确：1分
- ORDER BY合理：1分

---

### 第3题（5分）— 相关子查询

```sql
SELECT Sno, Cno, Grade
FROM SC SC1
WHERE Grade > (
    SELECT AVG(Grade)
    FROM SC SC2
    WHERE SC2.Cno = SC1.Cno
);
```

**评分标准：**
- 子查询求课程平均分正确：2分
- 相关条件(SC2.Cno=SC1.Cno)正确：2分
- 外层SELECT正确：1分

---

### 第4题（5分）— NOT EXISTS

```sql
SELECT Sno, Sname
FROM Student
WHERE NOT EXISTS (
    SELECT * FROM SC WHERE SC.Sno = Student.Sno
);
```

**评分标准：**
- NOT EXISTS结构正确：2分
- 子查询相关条件正确：2分
- 整体正确：1分

---

### 第5题（5分）— 双重NOT EXISTS

```sql
SELECT DISTINCT Sno
FROM SC SC1
WHERE NOT EXISTS (
    SELECT *
    FROM SC SC2
    WHERE SC2.Sno = '20180003'
      AND NOT EXISTS (
          SELECT *
          FROM SC SC3
          WHERE SC3.Sno = SC1.Sno AND SC3.Cno = SC2.Cno
      )
);
```

**评分标准：**
- 外层NOT EXISTS：1分
- 中间层关联20180003的课程：2分
- 内层关联当前学生同课程：1分
- 整体逻辑正确：1分

**考点：** 第3章 — 逻辑蕴涵查询 | **难度：** 较难

---

### 第6题（5分）— 数据更新

```sql
UPDATE Course
SET Ccredit = (
    SELECT ROUND(AVG(Grade) / 20, 0) FROM SC WHERE SC.Cno = Course.Cno
)
WHERE Cno = '81002';
```

或等价更新。

**评分标准：**
- UPDATE结构正确：1分
- 子查询聚合正确：2分
- 关联条件正确：1分
- 整体可执行：1分

---

## 五、函数依赖、候选码与范式（2小题，共10分）

### 第1题（5分）

**(A)⁺：**
```
初始：{A}
A→B → {A, B}
A→C → {A, B, C}
BC→D：B和C都在闭包中 → {A, B, C, D}
D→E → {A, B, C, D, E}
D→F → {A, B, C, D, E, F}
(A)⁺ = {A, B, C, D, E, F} = U
```

**候选码：A**（唯一候选码）
- (A)⁺ = U ✓
- A是单属性，无真子集

**评分标准：** 闭包计算(2分)、结果正确(1分)、候选码正确(2分)

---

### 第2题（5分）

1. 候选码：A（唯一）
2. 主属性：A；非主属性：B, C, D, E, F
3. **检查部分依赖：** 候选码A是单属性，不可能存在部分依赖 → 满足2NF ✓
4. **检查传递依赖：**
   - A→B：完全依赖 ✓
   - A→C：完全依赖 ✓
   - BC→D：BC不是超码（因为候选码是A），D是非主属性 → **传递依赖！**
   - D→E：D不是超码 → **传递依赖！**
   - D→F：D不是超码 → **传递依赖！**

5. **最高范式：2NF**
   - 满足1NF ✓、满足2NF ✓
   - **不满足3NF**：存在大量传递依赖

**分解为3NF：**
- R1(A, B, C)　主码：A
- R2(B, C, D)　主码：BC（外码：B, C引用R1）
- R3(D, E, F)　主码：D

**评分标准：** 2NF判断(1分)、传递依赖指出(2分)、正确分解(2分)

**考点：** 第6章 — 范式判断与分解 | **难度：** 中等

---

## 六、E-R图与关系模式转换（2小题，共10分）

### 第1题（5分）— E-R图

**实体及属性：**
- **客户(Customer)**：客户编号(CustID)、姓名(Cname)、电话(Phone)、地址(Address)
- **商品(Product)**：商品编号(ProdID)、名称(Pname)、单价(Price)、库存(Stock)
- **订单(Order)**：订单编号(OrderID)、下单日期(OrderDate)、状态(Status)

**联系：**
- **创建(Create)**：客户与订单之间1:N联系（一位客户可创建多个订单，每个订单只属于一位客户）
- **包含(Contain)**：订单与商品之间M:N联系
  - 联系属性：数量(Quantity)、成交单价(DealPrice)

**评分标准：** 三个实体及属性(2分)、1:N联系(1分)、M:N联系及属性(1分)、图形完整(1分)

---

### 第2题（5分）— 关系模式转换

1. **Customer(CustID, Cname, Phone, Address)**，主码：CustID
2. **Product(ProdID, Pname, Price, Stock)**，主码：ProdID
3. **Order(OrderID, OrderDate, Status, CustID)**，主码：OrderID，外码：CustID引用Customer(CustID)
4. **OrderItem(OrderID, ProdID, Quantity, DealPrice)**，主码：(OrderID, ProdID)，外码：OrderID引用Order(OrderID)，外码：ProdID引用Product(ProdID)

**评分标准：**
- Customer和Product正确：各1分
- Order正确（含1:N合并处理）：1分
- OrderItem正确（M:N独立关系模式）：2分（主码1分、外码1分）

---

## 七、恢复与并发控制（3小题，共11分）

### 第1题（4分）— 日志恢复

**UNDO：{T2, T3}**
- T2：BEGIN后未COMMIT → UNDO
- T3：BEGIN后已COMMIT → 但此处T3在故障前已提交，应放入REDO
  - 重新审查：T3有BEGIN，有COMMIT，故障时T3已提交
  - **修正：T3加入REDO队列，T2加入UNDO队列**

实际上：
- **UNDO：{T2}** — T2未提交
- **REDO：{T1, T3}** — T1和T3均已提交

T1的更新在故障后不一定被保存。如果T1提交后数据缓冲区的数据尚未写入磁盘，则故障后需要通过REDO操作将T1的更新(A: 100→200)重新写入数据库。

**评分标准：**
- UNDO正确：1.5分
- REDO正确：1.5分
- T1持久性分析正确：1分

---

### 第2题（3分）— 并发异常判断

```
T1: Read(A)=200; A=150; Write(A)=150
T2: Read(A)=150; A=120; Write(A)=120; COMMIT
T1: ROLLBACK
```

T2读取了T1修改的A=150，但T1随后回滚。A被恢复到200。T2基于"脏数据"150进行了计算。
**结论：读脏数据（Dirty Read）**。

**评分标准：** 正确判断异常类型(2分)、理由说明正确(1分)

---

### 第3题（4分）— 可串行化分析

**串行(T1→T2)：** A=10+10=20→20×2=40; B=20+20=40→40×2=80。最终：A=40, B=80

**串行(T2→T1)：** A=10×2=20→20+10=30; B=20×2=40→40+20=60。最终：A=30, B=60

**分析：** 若并发调度结果A=40, B=60，A等于(T1→T2)的结果，B等于(T2→T1)的结果。该结果不与任何一种串行顺序相同。

**结论：不可串行化**，因为不存在一种串行执行顺序能使A=40且B=60同时成立。

**评分标准：**
- 两种串行结果各1分：2分
- 不可串行化判断正确：1分
- 理由正确：1分

---

**— 试卷D答案完 —**

### 试卷D总评

| 项目 | 内容 |
|------|------|
| 总分 | 100分 ✓ |
| 难度 | 基础50% / 中等35% / 较难15% |
| 特色 | 除运算、双重NOT EXISTS、ALTER TABLE、多字段GROUP BY |
