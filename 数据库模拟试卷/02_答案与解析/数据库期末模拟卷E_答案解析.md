# 数据库期末模拟卷E 答案解析

---

## 一、选择题（10×1.5分=15分）

| 题号 | 答案 | 解析 |
|:--:|:--:|------|
| 1 | B | **模式**描述数据库中全体数据的整体逻辑结构，是所有用户的公共数据视图。 |
| 2 | B | 外模式—模式映像实现**逻辑数据独立性**：逻辑结构变化时，调整此映像使外模式不变。 |
| 3 | A | 等值连接保留两个关系中的比较属性列（可能重复），自然连接去掉重复属性列。 |
| 4 | B | `<> ALL`表示"不等于子查询结果中的所有值"，等价于NOT IN。 |
| 5 | C | NULL判断必须使用IS NULL或IS NOT NULL，不能使用= <>等比较运算符。 |
| 6 | D | 并非所有视图都可更新。含GROUP BY、聚合函数、DISTINCT的视图通常是不可更新的。 |
| 7 | B | GRANT用于授予权限，REVOKE用于收回权限，AUDIT用于设置审计。 |
| 8 | C | 3NF定义：每个非主属性都完全函数依赖于候选码，且不存在传递依赖。 |
| 9 | B | REDO操作是重新执行已提交事务的更新操作，将"更新后的值"写入数据库。 |
| 10 | B | 可串行化调度的定义：并发执行结果与某种串行执行结果相同。 |

### 考点与难度
| 题号 | 章节 | 考点 | 难度 |
|:--:|------|------|:--:|
| 1 | 第1章 | 模式定义 | 基础 |
| 2 | 第1章 | 逻辑数据独立性 | 基础 |
| 3 | 第2章 | 等值连接vs自然连接 | 基础 |
| 4 | 第3章 | ALL与NOT IN | 中等 |
| 5 | 第3章 | IS NULL | 基础 |
| 6 | 第3章 | 可更新视图 | 中等 |
| 7 | 第4章 | GRANT | 基础 |
| 8 | 第6章 | 3NF | 中等 |
| 9 | 第10章 | REDO操作 | 基础 |
| 10 | 第11章 | 可串行化 | 中等 |

---

## 二、简答与概念辨析题（2小题，共10分）

### 第1题（5分）

**答案：**

| | UNDO（撤销） | REDO（重做） |
|---|------------|------------|
| 适用情况 | 事务未提交（故障前未COMMIT） | 事务已提交但数据可能未写入磁盘 |
| 操作 | 将更新操作逆向执行（用旧值替换新值） | 重新执行更新操作（用新值覆盖当前值） |
| 恢复场景 | 事务故障、系统故障 | 系统故障、介质故障 |
| 基本原理 | 消除未完成事务的影响 | 确保已提交事务的持久性 |

**UNDO：** 反向扫描日志，对未提交事务的每个更新执行逆操作。
**REDO：** 正向扫描日志，对已提交事务的每个更新重新执行一次。

**评分标准：**
- UNDO定义和原理：2分
- REDO定义和原理：2分
- 两者区别总结：1分

**考点：** 第10章 — UNDO/REDO | **难度：** 基础

---

### 第2题（5分）

**答案：**

视图的四个主要作用：

1. **简化查询**：将复杂查询封装为视图，用户只需简单地SELECT
2. **安全性**：隐藏敏感列或行，不同用户看到不同视图（行列级访问控制）
3. **逻辑数据独立性**：当基表结构变化时，重建视图可保持应用程序不变
4. **多视角**：同一数据可呈现为不同视图，满足不同用户需求

**视图与逻辑数据独立性示例：**
原表Student(Sno, Sname, Ssex, Sbirthdate, Smajor)被拆分为SX(Sno, Sname, Sbirthdate)和SY(Sno, Ssex, Smajor)。创建视图：
```sql
CREATE VIEW Student(Sno, Sname, Ssex, Sbirthdate, Smajor) AS
SELECT SX.Sno, SX.Sname, SY.Ssex, SX.Sbirthdate, SY.Smajor
FROM SX, SY WHERE SX.Sno = SY.Sno;
```
应用程序仍查询Student视图，无需修改代码。这就是逻辑数据独立性。

**评分标准：**
- 四个作用各1分：4分
- 示例解释逻辑数据独立性：1分

**考点：** 第3章 — 视图 | **难度：** 基础

---

## 三、关系代数题（4小题，共15分）

### 第1题（3分）
$$\pi_{Sno, Sname}(\sigma_{Sdept='数学系'}(S))$$

---

### 第2题（4分）— 除运算

$$\pi_{Sno, Cno}(SC) \div \pi_{Cno}(\sigma_{Sno='S03'}(SC))$$

**语义：** 找出选课集合等于S03选课集合的学生学号。

**注意：** 严格来说除运算找的是"包含"关系（超集）。若要"完全相同"，需要再加条件约束课程数相等。但在本课程范围内，视为除运算的应用。

**评分标准：** S03的课程集合(2分)、除运算(1分)、投影正确(1分)

**考点：** 第2章 — 除运算 | **难度：** 较难

---

### 第3题（4分）
$$\pi_{Sno}(\sigma_{Cname='数据库原理'}(C) \bowtie SC) \cap \pi_{Sno}(\sigma_{Cname='操作系统'}(C) \bowtie SC)$$

**评分标准：** 两个课程各1.5分(含选择和连接)、交运算(0.5分)、整体正确(0.5分)

---

### 第4题（4分）
$$\pi_{Sno, Sname}(S) - \pi_{Sno, Sname}(S \bowtie \sigma_{Cno='C01'}(SC))$$

**评分标准：** 差运算两边各2分

---

## 四、SQL综合题（6小题，共32分）

### 第1题（5分）— 触发器

```sql
CREATE TRIGGER Update_Grade
BEFORE UPDATE ON SC
REFERENCING NEW AS newTuple
FOR EACH ROW
BEGIN
    IF newTuple.Grade < 0 THEN
        newTuple.Grade := 0;
    END IF;
    IF newTuple.Grade > 100 THEN
        newTuple.Grade := 100;
    END IF;
END;
```

**评分标准：**
- CREATE TRIGGER语法正确：1分
- BEFORE UPDATE事件正确：1分
- FOR EACH ROW正确：1分
- 条件判断和修正逻辑正确：2分（两个IF各1分）

**考点：** 第5章 — 触发器 | **难度：** 中等

---

### 第2题（5分）— 聚合

```sql
SELECT S.Sno, Sname, COUNT(DISTINCT SC.Cno) AS CourseCount
FROM S, SC
WHERE S.Sno = SC.Sno
GROUP BY S.Sno, Sname
HAVING COUNT(DISTINCT SC.Cno) >= 2
ORDER BY CourseCount DESC;
```

**评分标准：**
- 连接正确：1分
- GROUP BY正确：1分
- HAVING COUNT >= 2：1分
- COUNT(DISTINCT Cno)：1分
- ORDER BY降序：1分

---

### 第3题（5分）— 双重NOT EXISTS

```sql
SELECT Sno, Sname
FROM S
WHERE NOT EXISTS (
    SELECT * FROM C
    WHERE NOT EXISTS (
        SELECT * FROM SC
        WHERE SC.Sno = S.Sno AND SC.Cno = C.Cno
    )
);
```

**语义：** 不存在一门课该学生没有选——即选了所有课。

**评分标准：**
- 外层NOT EXISTS：1分
- 中间层关联全部课程：1分
- 内层关联学生的选课：2分
- 逻辑正确：1分

---

### 第4题（6分）— 逻辑蕴涵

```sql
SELECT Sno, Sname
FROM S
WHERE NOT EXISTS (
    SELECT * FROM SC SC1
    WHERE SC1.Sno = 'S01'
      AND NOT EXISTS (
          SELECT * FROM SC SC2
          WHERE SC2.Sno = S.Sno AND SC2.Cno = SC1.Cno
      )
);
```

**逻辑：** 不存在S01选修的课程而该学生没有选修。即该学生选修了S01所选的全部课程。

**评分标准：**
- 外层NOT EXISTS：1分
- 中间层关联S01：2分
- 内层NOT EXISTS：2分
- 整体逻辑正确：1分

**考点：** 第3章 — 逻辑蕴涵/双重NOT EXISTS | **难度：** 较难

---

### 第5题（5分）— 外连接

```sql
SELECT S.Sno, Sname, SC.Cno, Grade
FROM S LEFT OUTER JOIN SC ON S.Sno = SC.Sno;
```

**评分标准：**
- LEFT OUTER JOIN语法正确：2分
- ON条件正确：1分
- SELECT字段正确：1分
- 外连接概念应用正确：1分

---

### 第6题（6分）— 级联删除

```sql
DELETE FROM SC
WHERE Cno = (SELECT Cno FROM C WHERE Cname = 'C语言程序设计');

DELETE FROM C
WHERE Cname = 'C语言程序设计';
```

**执行顺序：** 必须先删除SC中的选课记录（子表），再删除C中的课程记录（主表）。因为SC的外码引用C的主码，若先删C会导致参照完整性违反。

**评分标准：**
- DELETE SC正确：2分
- DELETE C正确：2分
- 顺序说明正确：2分

---

## 五、函数依赖、候选码与范式（2小题，共10分）

### 第1题（5分）

**(AB)⁺：**
```
初始：{A, B}
B→D → {A, B, D}
AB→C → {A, B, C, D}
AB→E → {A, B, C, D, E}
E→G → {A, B, C, D, E, G}
G→H → {A, B, C, D, E, G, H}
(AB)⁺ = U = {A, B, C, D, E, G, H}
```

**(AE)⁺：**
```
初始：{A, E}
E→G → {A, E, G}
G→H → {A, E, G, H}
(AE)⁺ = {A, E, G, H} ≠ U
```

**候选码：AB**是候选码。检查是否有其他候选码：
- A⁺ = {A} ≠ U
- B⁺ = {B, D} ≠ U
- AE⁺ = {A, E, G, H} ≠ U
- AB是唯一的候选码

---

### 第2题（5分）

1. 候选码：AB；主属性：A, B；非主属性：C, D, E, G, H
2. **部分依赖：** B→D中B⊂AB，非主属性D部分依赖于候选码AB → **违反2NF！**
3. **最高范式：1NF**
   - 不满足2NF：B→D使非主属性D部分依赖于码AB

**分解为3NF：**
- R1(A, B, C, E)　主码：AB（含AB→C, AB→E）
- R2(B, D)　　　　主码：B（含B→D）
- R3(E, G)　　　　主码：E（含E→G）
- R4(G, H)　　　　主码：G（含G→H）

或进一步合并：
- R1(A, B, C, E)　主码：AB
- R2(B, D)　　　　主码：B
- R3(E, G, H)　　　主码：E

**评分标准：** 候选码正确(1分)、部分依赖指出(1分)、1NF判断(1分)、分解方案(2分)

**考点：** 第6章 — B→D部分依赖/1NF | **难度：** 中等

---

## 六、E-R图与关系模式转换（2小题，共10分）

### 第1题（5分）— E-R图

**实体及属性：**
- **宿舍楼(Building)**：楼号(BldID)、楼名(BldName)、层数(Floors)、管理员(Manager)
- **房间(Room)**：房间号(RoomID)、面积(Area)、可住人数(Capacity)
- **学生(Student)**：学号(Sno)、姓名(Sname)、性别(Sex)、电话(Phone)

**联系：**
- **包含(Contains)**：宿舍楼与房间之间1:N联系
- **入住(Assign)**：房间与学生之间1:N联系，入住日期(AssignDate)

---

### 第2题（5分）— 关系模式转换

1. **Building(BldID, BldName, Floors, Manager)**，主码：BldID
2. **Room(RoomID, Area, Capacity, BldID)**，主码：RoomID，外码：BldID引用Building(BldID)
3. **Student(Sno, Sname, Sex, Phone, RoomID, AssignDate)**，主码：Sno，外码：RoomID引用Room(RoomID)

**说明：** 1:N联系(Contains)合并到N端Room。1:N联系(Assign)合并到N端Student（入住日期也并入）。

**评分标准：**
- Building正确：1分
- Room正确（含1:N合并、外码）：1.5分
- Student正确（含入住属性、外码）：1.5分
- 整体标注完整：1分

---

## 七、恢复与并发控制（2小题，共8分）

### 第1题（4分）— 日志恢复

**(1) UNDO：{T1, T2}；REDO：{T3}**
- T1：BEGIN后未COMMIT → UNDO
- T2：BEGIN后未COMMIT → UNDO
- T3：BEGIN后已COMMIT → REDO

**(2) T1的处理：**
- T1对A的更新（旧5→新10）：UNDO，A恢复到5
- T1对D的更新（旧30→新40）：UNDO，D恢复到30
- 因为T1未提交，所有更新都应撤销

**(3) T0是否受影响：**
T0已提交且写入磁盘，不受此次故障影响。恢复操作只针对故障时未完成或未持久化的事务。

**评分标准：** UNDO/REDO正确(2分)、T1处理正确(1分)、T0不受影响理由(1分)

---

### 第2题（4分）— 并发控制

**(1) 最终值：**

**调度A：**
```
T1: Slock X; Read(X)=100; Unlock X
T2: Slock X; Read(X)=100; Unlock X
T1: Xlock X; X=70; Write(X)=70; Unlock X
T2: Xlock X; X=150; Write(X)=150; Unlock X
最终：X=150
```
T2基于旧值100计算150，但实际当前值应为70。T2覆盖了T1的修改。

**调度B：**
```
T1: Slock X; Read(X)=100; Xlock X; X=70; Write(X)=70; Unlock X
T2: Slock X; Read(X)=70; Xlock X; X=120; Write(X)=120; Unlock X
最终：X=120
```
T2在T1释放X锁后才获取S锁和X锁，读到的是T1更新后的值70。

**(2) 调度B满足两段锁协议**，因为每个事务的所有加锁操作都在第一次解锁之前完成。调度A不满足（T1在Unlock S之后又申请X锁）。

**(3) 不满足2PL不一定意味着并发执行不正确。** 2PL是可串行化的充分条件而非必要条件。某些不满足2PL的调度仍可能是可串行化的。

**评分标准：**
- 两个调度的最终值正确：2分
- 正确判断调度B满足2PL：1分
- 正确理解2PL是充分非必要条件：1分

**考点：** 第11章 — 两段锁协议 | **难度：** 中等

---

**— 试卷E答案完 —**

### 试卷E总评

| 项目 | 内容 |
|------|------|
| 总分 | 100分 ✓ |
| 难度 | 基础50% / 中等35% / 较难15% |
| SQL分值 | 32分（最高） |
| 特色 | 触发器代码、外连接、双重NOT EXISTS、逻辑蕴涵 |
