# 数据库期末模拟卷F 答案解析

---

## 一、选择题（10×1.5分=15分）

| 题号 | 答案 | 解析 |
|:--:|:--:|------|
| 1 | B | 模式也称**概念模式或逻辑模式**，描述全体数据的整体逻辑结构。 |
| 2 | B | **物理数据独立性**：当物理存储结构改变时，通过调整模式—内模式映像，使上层不受影响，应用程序不必修改。 |
| 3 | A | 自然连接要求两个关系**至少有一个同名属性**，基于同名属性等值比较。 |
| 4 | B | SUM(列名)忽略NULL值。COUNT(*)不忽略NULL（统计所有行）。 |
| 5 | B | WITH CHECK OPTION限制视图上的INSERT/UPDATE操作，确保修改后的数据仍满足视图的WHERE条件。 |
| 6 | B | 审计机制记录所有数据库操作到审计日志中，用于事后分析和追责。 |
| 7 | B | BCNF定义：对于任何非平凡FD X→Y，X必须是超码（包含候选码）。 |
| 8 | B | 介质故障恢复：先装入最近后备副本恢复到一致状态，再根据日志REDO已提交事务。 |
| 9 | C | X锁与任何锁都互斥。T1持有X锁时，T2不能加任何类型的锁。 |
| 10 | B | 两段锁协议**不能**避免死锁（如T1和T2各持有一部分锁并相互等待）。 |

### 考点与难度
| 题号 | 章节 | 考点 | 难度 |
|:--:|------|------|:--:|
| 1 | 第1章 | 模式 | 基础 |
| 2 | 第1章 | 物理数据独立性 | 基础 |
| 3 | 第2章 | 自然连接 | 基础 |
| 4 | 第3章 | 聚合函数与NULL | 中等 |
| 5 | 第3章 | WITH CHECK OPTION | 中等 |
| 6 | 第4章 | 审计 | 基础 |
| 7 | 第6章 | BCNF | 中等 |
| 8 | 第10章 | 介质故障恢复 | 基础 |
| 9 | 第11章 | X锁互斥 | 基础 |
| 10 | 第11章 | 2PL不能避免死锁 | 中等 |

---

## 二、简答与概念辨析题（2小题，共10分）

### 第1题（5分）

**答案：**

两级映像：
1. **外模式—模式映像**：定义外模式与模式的对应关系 → 实现**逻辑数据独立性**
2. **模式—内模式映像**：定义模式与内模式的对应关系 → 实现**物理数据独立性**

**模式变化示例：** 若在Student表中增加一列"Email"：
- 模式中增加了Email列
- 修改外模式—模式映像：对于不需要Email列的外模式，在映像中排除此列
- 应用程序通过外模式访问数据，看不到此变化
- 从而实现了逻辑数据独立性

**评分标准：**
- 两个映像及各自独立性：各1.5分（共3分）
- 具体示例解释正确：2分

**考点：** 第1章 — 两级映像与数据独立性 | **难度：** 基础

---

### 第2题（5分）

**答案：**

| 并发异常 | 定义 | 发生条件 |
|---------|------|---------|
| **丢失修改** | 两个事务读同一数据并修改，后提交的覆盖先提交的 | 两个事务同时写同一数据 |
| **不可重复读** | 事务内两次读同一数据，中间被另一事务修改，两次结果不同 | 一个事务读、另一个事务写 |
| **读脏数据** | 事务读到另一事务未提交的修改，后该修改被回滚 | 读取未提交的修改 |

**三级封锁协议避免的异常：**

| 协议级别 | 避免丢失修改 | 避免读脏数据 | 避免不可重复读 |
|---------|:--:|:--:|:--:|
| 一级（X锁到事务结束） | ✓ | ✗ | ✗ |
| 二级（+S锁读后释放） | ✓ | ✓ | ✗ |
| 三级（S锁到事务结束） | ✓ | ✓ | ✓ |

**评分标准：**
- 三种异常定义正确：各1分
- 三级协议避免情况正确：2分

**考点：** 第11章 — 并发异常与封锁协议 | **难度：** 基础

---

## 三、关系代数题（4小题，共15分）

### 第1题（3分）
$$\pi_{Sno, Sname}(\sigma_{Smajor='SE' \land Sbirthdate > '2000-06-01'}(Student))$$

---

### 第2题（4分）
$$\pi_{Sno}(\sigma_{Cno='81001'}(SC)) \cup \pi_{Sno}(\sigma_{Cno='81002'}(SC))$$

---

### 第3题（4分）
$$Student - \pi_{Student.*}(Student \bowtie SC)$$

或：
$$\sigma_{Sno \notin \pi_{Sno}(SC)}(Student)$$

实际规范写法为差运算：
$$Student \bowtie (\pi_{Sno}(Student) - \pi_{Sno}(SC))$$

**评分标准：** 全量学生(1分)、选了课的学生(1分)、差运算(1分)、投影正确(1分)

---

### 第4题（4分）
$$\pi_{Sno, Cno}(SC) \div \pi_{Cno}(\sigma_{Sno='20180004'}(SC))$$

**评分标准：** 20180004的课程集合(2分)、除运算(1分)、整体正确(1分)

---

## 四、SQL综合题（6小题，共31分）

### 第1题（5分）— 视图

```sql
CREATE VIEW V_StudentCourse AS
SELECT Student.Sno, Sname, SC.Cno, Cname, Grade
FROM Student, SC, Course
WHERE Student.Sno = SC.Sno
  AND SC.Cno = Course.Cno
  AND Grade IS NOT NULL;
```

**WITH CHECK OPTION合理性：**
在此视图上添加WITH CHECK OPTION不太合理。因为视图涉及三表连接，且包含聚合条件等，通常这类复杂视图是不可更新的，无法通过视图进行INSERT/UPDATE/DELETE。若视图基于单表的行子集（如IS_Student WHERE Smajor='IS'），则WITH CHECK OPTION有意义。

**评分标准：**
- CREATE VIEW语法：1分
- SELECT三表连接正确：2分
- Grade IS NOT NULL：1分
- 对CHECK OPTION的合理性分析：1分

---

### 第2题（5分）— INTERSECT/IN

```sql
SELECT Sno, Sname
FROM Student
WHERE Sno IN (
    SELECT Sno FROM SC WHERE Cno = '81001'
    INTERSECT
    SELECT Sno FROM SC WHERE Cno = '81002'
);
```

或等价地用嵌套IN：
```sql
SELECT Sno, Sname FROM Student
WHERE Sno IN (SELECT Sno FROM SC WHERE Cno = '81001')
  AND Sno IN (SELECT Sno FROM SC WHERE Cno = '81002');
```

---

### 第3题（5分）— 每门课最高分学生

```sql
SELECT Cno, Sno, Grade
FROM SC SC1
WHERE Grade = (
    SELECT MAX(Grade) FROM SC SC2 WHERE SC2.Cno = SC1.Cno
);
```

---

### 第4题（6分）— 逻辑蕴涵

```sql
SELECT DISTINCT Sno, Sname
FROM Student
WHERE NOT EXISTS (
    SELECT * FROM SC SC1
    WHERE SC1.Sno = '20180001'
      AND NOT EXISTS (
          SELECT * FROM SC SC2
          WHERE SC2.Sno = Student.Sno
            AND SC2.Cno = SC1.Cno
      )
);
```

**评分标准：**
- 外层NOT EXISTS：1分
- 中间层关联20180001的课程：2分
- 内层关联当前学生：2分
- 整体语义正确：1分

**考点：** 第3章 — 逻辑蕴涵/双重NOT EXISTS | **难度：** 较难

---

### 第5题（5分）— INSERT

```sql
INSERT INTO SC (Sno, Cno, Semester, Teachingclass)
VALUES ('20180005', '81007', '20212', '81007-01');
```

**说明：** Grade列不指定，自动取NULL（或默认值）。

---

### 第6题（5分）— DELETE with subquery

```sql
DELETE FROM Student
WHERE Sno NOT IN (
    SELECT DISTINCT Sno FROM SC
);
```

**注意：** 必须使用NOT IN或NOT EXISTS，确保语义正确。

---

## 五、函数依赖、候选码与范式（2小题，共10分）

### 第1题（5分）

**(A)⁺：**
```
初始：{A}
A→BC → {A, B, C}
B→D → {A, B, C, D}
C→E → {A, B, C, D, E}
E→G → {A, B, C, D, E, G}
(A)⁺ = {A, B, C, D, E, G} = U
```

**候选码：A**（唯一候选码），因为A是单属性且(A)⁺ = U。

**主属性：** A；**非主属性：** B, C, D, E, G

---

### 第2题（5分）

1. 候选码：A
2. 主属性：A；非主属性：B, C, D, E, G
3. **检查2NF：** 候选码A是单属性，无部分依赖的可能 → 满足2NF ✓
4. **检查3NF：**
   - A→BC：完全依赖 ✓
   - B→D：B不是超码，D是非主属性 → **传递依赖！**
   - C→E：C不是超码，E是非主属性 → **传递依赖！**
   - E→G：E不是超码，G是非主属性 → **传递依赖！**
5. **最高范式：2NF**，不满足3NF
6. **违反BCNF的FD：** B→D, C→E, E→G（各项左边都不是超码）

**分解为BCNF：**
- R1(A, B, C)　主码：A（保持A→B, A→C）
- R2(B, D)　　　主码：B
- R3(C, E)　　　主码：C
- R4(E, G)　　　主码：E

或合并为3NF：R1(A,B,C), R2(B,D), R3(C,E,G)

**评分标准：** 候选码(1分)、2NF判断(1分)、指出传递依赖/违反BCNF的FD(2分)、分解方案(1分)

**考点：** 第6章 — BCNF判断与分解 | **难度：** 较难

---

## 六、E-R图与关系模式转换（2小题，共10分）

### 第1题（5分）— E-R图

**实体及属性：**
- **设备(Equipment)**：设备编号(EquipID)、名称(Ename)、型号(Model)、购置日期(PurDate)
- **维修工人(Worker)**：工号(WorkerID)、姓名(Wname)、技能等级(SkillLvl)、电话(Phone)
- **报修单(Repair)**：报修编号(RepairID)、故障描述(FaultDesc)、报修日期(RepDate)

**联系：**
- **报修(Report)**：设备与报修单之间1:N联系（一台设备可多次报修）
- **维修(Assign)**：报修单与工人之间1:N联系
  - 联系属性：维修开始时间(StartTime)、结束时间(EndTime)、维修结果(Result)、更换配件(Part)

---

### 第2题（5分）— 关系模式转换

1. **Equipment(EquipID, Ename, Model, PurDate)**，主码：EquipID
2. **Worker(WorkerID, Wname, SkillLvl, Phone)**，主码：WorkerID
3. **RepairOrder(RepairID, FaultDesc, RepDate, EquipID, WorkerID, StartTime, EndTime, Result, Part)**
   - 主码：RepairID
   - 外码：EquipID引用Equipment(EquipID)
   - 外码：WorkerID引用Worker(WorkerID)

**分析：** "报修"和"维修"合并为一个关系模式RepairOrder，因为一次报修对应一次维修，是1:1的关系。两个1:N联系分别合并到N端（报修单端）。

**评分标准：**
- Equipment正确：1分
- Worker正确：1分
- RepairOrder正确（合并处理、含主码外码）：3分

---

## 七、恢复与并发控制（2小题，共9分）

### 第1题（4分）— 日志恢复

**(1) 队列判断：**
- **初始UNDO队列（从检查点）：{T2, T3}**
- 正向扫描：
  - T2提交 → UNDO→REDO：T2移入REDO
  - T4开始 → 加入UNDO
  - T4提交 → UNDO→REDO：T4移入REDO
  - T3未提交 → 保留在UNDO
- **最终UNDO：{T3}；REDO：{T2, T4}**

**(2) T3的处理：**
T3需要UNDO。撤销操作：
- T3: UPDATE W（旧60→新80）→ 恢复到60
- T3: UPDATE X（旧40→新55）→ 恢复到40

**(3) 检查点的作用：**
检查点确定了恢复扫描的起点。从检查点开始正向扫描，避免扫描整个日志文件，缩短恢复时间。检查点前的已提交事务（如可能的T1）已确保持久化，无需REDO。

---

### 第2题（5分）— 可串行化与2PL

**(1) 并发执行计算：**
```
T1: Read(A)=10; A=15; Write(A)=15
T2:               Read(B)=20; B=40; Write(B)=40
T3:                             Read(A)=15; A=12; Write(A)=12
T1:               Read(B)=40; B=35; Write(B)=35   (注意：T1读到T2更新后的B=40)
T2:                                          Read(C)=30; C=40; Write(C)=40
T3:                                          Read(C)=40; C=120; Write(C)=120
最终：A=12, B=35, C=120
```

**(2) 等价的串行顺序：**
检查T1→T2→T3：A=10+5=15; B=20×2=40; A=15−3=12; B=40−5=35; C=30+10=40; C=40×3=120。结果A=12, B=35, C=120。
这与并发执行结果一致！因此调度等价于T1→T2→T3串行执行。**是可串行化的。**

**(3) 2PL调度设计：**
```
T1: Xlock A; Read(A); A=A+5; Write(A); Xlock B; Read(B); B=B-5; Write(B); Unlock A; Unlock B; COMMIT
T2: Xlock B; Read(B); B=B*2; Write(B); Xlock C; Read(C); C=C+10; Write(C); Unlock B; Unlock C; COMMIT
```
实际执行中T2的Xlock B会等待T1释放B的锁。

**评分标准：**
- 并发执行结果计算正确：2分
- 可串行化判断正确：1分
- 等价串行顺序：1分
- 2PL加锁序列合理：1分

**考点：** 第11章 — 可串行化/2PL | **难度：** 较难

---

**— 试卷F答案完 —**

### 试卷F总评

| 项目 | 内容 |
|------|------|
| 总分 | 100分 ✓ |
| 难度 | 基础48% / 中等37% / 较难15% |
| SQL分值 | 31分 |
| 特色 | WITH CHECK OPTION、BCNF分解、三事务调度分析、逻辑蕴涵 |
