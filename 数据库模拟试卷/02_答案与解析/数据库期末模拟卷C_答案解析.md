# 数据库期末模拟卷C 答案解析

---

## 一、选择题（10×1.5分=15分）

| 题号 | 答案 | 解析 |
|:--:|:--:|------|
| 1 | B | **模式**（也称为概念模式或逻辑模式）描述数据库中全体数据的整体逻辑结构和特征。 |
| 2 | A | 外模式—模式映像定义了外模式和模式的对应关系，模式变化时调整此映像可保持外模式不变，实现逻辑数据独立性。 |
| 3 | C | 选择(σ)、投影(π)、连接(⋈)、除(÷)属于专门的关系运算。并(∪)、交(∩)、差(−)、笛卡尔积(×)属于传统集合运算。 |
| 4 | C | `LIKE '王__'`中两个下划线`_`各匹配一个任意字符，因此匹配"王"后跟恰好两个字符的字符串，即长度为3的字符串。"王一三"长度为3，但需要检查：王+两个任意字符=王一二（3字）。实际'王__'匹配3字符（中文算一个字符），所以"王一二"匹配。 |
| 5 | B | `DROP VIEW`用于删除视图。DELETE用于删除表中的数据行。 |
| 6 | B | 触发器的事件(Event)是对表的INSERT、UPDATE或DELETE操作。 |
| 7 | B | MAC规则：向下读（不可读比自己密级高的数据）、向上写（不可写比自己密级低的数据），防止高密级数据泄露。 |
| 8 | A | 根据Armstrong公理系统的传递律：若A→B且B→C，则A→C。 |
| 9 | B | 检查点用于缩短恢复时扫描日志的范围，从最后一个检查点开始扫描即可。 |
| 10 | A | 三级封锁协议要求S锁和X锁均持续到事务结束，可以避免丢失修改、读脏数据和不可重复读。但不能避免死锁。 |

### 考点与难度
| 题号 | 章节 | 考点 | 难度 |
|:--:|------|------|:--:|
| 1 | 第1章 | 模式 | 基础 |
| 2 | 第1章 | 逻辑数据独立性 | 基础 |
| 3 | 第2章 | 关系代数分类 | 基础 |
| 4 | 第3章 | LIKE模式匹配 | 中等 |
| 5 | 第3章 | DROP VIEW | 基础 |
| 6 | 第5章 | 触发器事件 | 基础 |
| 7 | 第4章 | MAC规则 | 中等 |
| 8 | 第6章 | Armstrong公理 | 基础 |
| 9 | 第10章 | 检查点 | 中等 |
| 10 | 第11章 | 封锁协议 | 中等 |

---

## 二、简答与概念辨析题（2小题，共10分）

### 第1题（5分）

**答案：**

| 比较维度 | 存取控制 | 审计机制 |
|---------|--------|--------|
| 性质 | **预防性**措施 | **检测性**措施 |
| 时机 | 操作执行前 | 操作执行后 |
| 作用 | 阻止未授权操作 | 记录已发生的操作，用于事后追责 |
| 实现方式 | GRANT/REVOKE/DAC/MAC | AUDIT语句，写入审计日志 |
| 侧重点 | 事前防护 | 事后追溯 |

**审计属于检测性措施**，因为它在操作发生后才记录日志，不能阻止非法操作的发生，但可以发现和追查非法操作，起到震慑和改进安全策略的作用。

**评分标准：**
- 正确区分存取控制和审计的性质：2分
- 列出至少3项区别：2分
- 正确说明审计是检测性措施及原因：1分

**考点：** 第4章 — 审计机制 | **难度：** 基础

---

### 第2题（5分）

**答案：**

| | WHERE | HAVING |
|---|-------|--------|
| 执行时机 | 在GROUP BY分组之前 | 在GROUP BY分组之后 |
| 作用对象 | 原始表中的行（逐行筛选） | 分组聚合后的组（逐组筛选） |
| 能否含聚合函数 | 不能 | 可以 |
| 典型用途 | 行级过滤（如Grade>60） | 组级过滤（如AVG(Grade)>80） |

**执行顺序：** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

**评分标准：**
- 执行时机区别：2分
- 适用对象区别：1分
- 聚合函数使用限制：1分
- 表述完整清晰：1分

**考点：** 第3章 SQL — WHERE vs HAVING | **难度：** 基础

---

## 三、关系代数题（4小题，共15分）

### 第1题（3分）
$$\sigma_{Sage \geq 20 \land Sage \leq 22}(S)$$

**评分标准：** 选择条件两端正确(各1分)、逻辑与正确(1分)

---

### 第2题（4分）
$$\pi_{Sno, Sname}(\sigma_{Sdept='计算机系'}(S) \bowtie \sigma_{Cname='数据库原理'}(C) \bowtie SC)$$

**评分标准：** 选择计算机系(1分)、选择数据库原理(1分)、多表连接(1分)、投影正确(1分)

---

### 第3题（4分）
$$\pi_{Sno}(S) - \pi_{Sno}(\sigma_{Cno='81001'}(SC))$$

**评分标准：** 全量学生学号(1分)、选了81001的学号(1分)、差运算(1分)、整体正确(1分)

**易错点：** 写成$\sigma_{Cno \neq '81001'}(SC)$，这只是选了其他课，不等于"没选81001"。

---

### 第4题（4分）
$$\pi_{Sno, Sname}(S \bowtie (\pi_{Sno}(\sigma_{Cno='81001'}(SC)) \cap \pi_{Sno}(\sigma_{Cno='81002'}(SC))))$$

**评分标准：** 选81001的学号(1分)、选81002的学号(1分)、交运算(1分)、与学生表连接获取姓名(1分)

---

## 四、SQL综合题（6小题，共31分）

### 第1题（5分）— 建表

```sql
CREATE TABLE S (
    Sno   CHAR(8) CONSTRAINT PK_S PRIMARY KEY,
    Sname VARCHAR(20) CONSTRAINT NN_Sname NOT NULL,
    Sage  SMALLINT CONSTRAINT CK_Sage CHECK (Sage >= 15 AND Sage <= 30),
    Sdept VARCHAR(40)
);
```

**评分标准：**
- 主码及约束名PK_S：1分
- NOT NULL及约束名NN_Sname：1分
- CHECK约束及约束名CK_Sage：1分
- 数据类型合理：1分
- 语法完整：1分

---

### 第2题（5分）— 聚合分组

```sql
SELECT Cno, COUNT(*) AS StuCount, MAX(Grade) AS MaxG,
       MIN(Grade) AS MinG, AVG(Grade) AS AvgG
FROM SC
GROUP BY Cno
HAVING COUNT(*) >= 5
ORDER BY StuCount DESC;
```

**评分标准：**
- COUNT/MAX/MIN/AVG四个聚合函数各0.5分：2分
- GROUP BY正确：1分
- HAVING筛选条件正确：1分
- ORDER BY降序正确：1分

---

### 第3题（5分）— 嵌套聚合

```sql
SELECT Sdept, AVG(Grade) AS DeptAvg
FROM S, SC
WHERE S.Sno = SC.Sno
GROUP BY Sdept
HAVING AVG(Grade) > (
    SELECT AVG(Grade)
    FROM S, SC
    WHERE S.Sno = SC.Sno AND Sdept = '计算机系'
);
```

**评分标准：**
- 子查询求计算机系平均分：2分
- 外层按系分组：1分
- HAVING比较正确：1分
- 连接条件正确：1分

---

### 第4题（6分）— 双重NOT EXISTS（逻辑蕴涵）

```sql
SELECT Sno, Sname
FROM S
WHERE NOT EXISTS (
    SELECT *
    FROM SC SC1
    WHERE SC1.Sno = 'S01'
      AND NOT EXISTS (
          SELECT *
          FROM SC SC2
          WHERE SC2.Sno = S.Sno
            AND SC2.Cno = SC1.Cno
      )
);
```

**逻辑解释：** 不存在S01选修的一门课程，而该学生没有选修。即该学生选修了S01所选的全部课程。

**评分标准：**
- 外层NOT EXISTS结构：1分
- 中间层关联S01的课程：2分
- 内层关联当前学生同课程：2分
- 整体双重NOT EXISTS语义正确：1分

**考点：** 第3章 — 逻辑蕴涵查询 | **难度：** 较难

---

### 第5题（5分）— 数据更新

```sql
UPDATE S
SET Sdept = '待分配'
WHERE Sno NOT IN (
    SELECT DISTINCT Sno FROM SC
);
```

**评分标准：**
- UPDATE结构正确：1分
- 子查询正确（选过课的学生）：2分
- NOT IN条件正确：1分
- SET子句正确：1分

---

### 第6题（5分）— 视图

```sql
CREATE VIEW CS_Student AS
SELECT Sno, Sname, Sage
FROM S
WHERE Sdept = '计算机系'
WITH CHECK OPTION;
```

**WITH CHECK OPTION作用：** 通过该视图插入的数据必须满足Sdept='计算机系'的条件。若尝试插入Sdept不是"计算机系"的记录，DBMS将拒绝操作。修改时若将Sdept改为其他系，也会被拒绝。

**评分标准：**
- CREATE VIEW语法正确：1分
- SELECT子句正确：1分
- WHERE条件正确：1分
- WITH CHECK OPTION正确：1分
- 对CHECK OPTION的功能理解正确：1分

**考点：** 第3章 — 视图/WITH CHECK OPTION | **难度：** 中等

---

## 五、函数依赖、候选码与范式（2小题，共10分）

### 第1题（5分）

**(AB)⁺：**
```
初始：{A, B}
AB→C → {A, B, C}
AB→D → {A, B, C, D}
D→E → {A, B, C, D, E}
C→D（D已在）→ {A, B, C, D, E}
(AB)⁺ = {A, B, C, D, E} = U ✓
```

**(AC)⁺：**
```
初始：{A, C}
C→D → {A, C, D}
D→E → {A, C, D, E}
(AC)⁺ = {A, C, D, E} ≠ U
```

**候选码：** AB（唯一候选码）
- (AB)⁺ = U ✓
- A⁺ = {A} ≠ U
- B⁺ = {B} ≠ U
- AB无真子集的闭包等于U

**评分标准：** (AB)⁺正确(2分)、候选码正确(2分)、推理完整(1分)

---

### 第2题（5分）

**范式分析：**

1. 候选码：AB
2. 主属性：A, B；非主属性：C, D, E
3. **检查部分依赖：**
   - AB→C：完全依赖 ✓（A-/->C, B-/->C）
   - AB→D：**存在部分依赖**！因为AB→C且C→D，D实际上通过C依赖于AB
   - 但严格来说：AB→D是一条显式FD，检查是否有AB的真子集能决定D？
     - A⁺ = {A}，D不在其中
     - B⁺ = {B}，D不在其中
     - 所以AB→D是完全函数依赖 ✓

4. **检查传递依赖：**
   - AB→C（完全依赖），C→D（C不是超码，D是非主属性）
   - 存在传递依赖：AB→C→D

5. **最高范式：2NF**
   - 满足1NF ✓
   - 满足2NF（无非主属性对候选码的部分依赖）✓
   - 不满足3NF：存在非主属性D对候选码AB的传递依赖（通过C→D）
   - C→D中C不是超码，D是非主属性

**分解为3NF：**
- R1(A, B, C, E)　主码：AB
- R2(C, D)　　　　主码：C

**评分标准：**
- 候选码正确：1分
- 2NF判断正确：1分
- 3NF分析正确（指出传递依赖）：2分
- 分解方案合理：1分

**考点：** 第6章 — 3NF判断与分解 | **难度：** 中等

---

## 六、E-R图与关系模式转换（2小题，共10分）

### 第1题（5分）— E-R图

**实体及属性：**
- **员工(Employee)**：工号(EmpID)、姓名(Ename)、职位(Position)、入职日期(HireDate)
- **项目(Project)**：项目编号(ProjID)、项目名称(Pname)、开始日期(StartDate)、预算(Budget)

**联系：**
- **参与(Participate)**：员工与项目之间M:N联系
  - 联系属性：角色(Role)、工时占比(WorkPercentage)

**Mermaid图：**
```mermaid
erDiagram
    Employee ||--o{ Participate : "1 N"
    Project ||--o{ Participate : "1 N"
    Employee {
        string EmpID PK
        string Ename
        string Position
        date HireDate
    }
    Project {
        string ProjID PK
        string Pname
        date StartDate
        decimal Budget
    }
    Participate {
        string Role
        float WorkPercentage
    }
```

**评分标准：** 实体识别正确(2分)、M:N联系正确(1分)、联系属性标注正确(1分)、图形完整(1分)

---

### 第2题（5分）— 关系模式转换

1. **Employee(EmpID, Ename, Position, HireDate)**
   - 主码：EmpID

2. **Project(ProjID, Pname, StartDate, Budget)**
   - 主码：ProjID

3. **Participate(EmpID, ProjID, Role, WorkPercentage)**
   - 主码：(EmpID, ProjID)
   - 外码：EmpID引用Employee(EmpID)
   - 外码：ProjID引用Project(ProjID)

**说明：** M:N联系必须转换为独立关系模式，两实体的主码组合成为此关系模式的主码。

**评分标准：**
- 两个实体转换正确：各1分
- M:N联系独立关系模式：2分（主码正确1分，外码正确1分）
- 整体标注完整：1分

---

## 七、恢复与并发控制（3小题，共9分）

### 第1题（3分）— 并发异常判断

**调度1：**
```
T1: Read(A); T2: Read(A); T2: A=A-10, Write(A); T1: A=A+5, Write(A)
```
- **丢失修改**：T1的写入覆盖了T2的修改。T1基于旧值A计算A+5并写入，T2对A的−10修改丢失。

**调度2：**
```
T1: Read(A); T2: A=A+10, Write(A); T1: Read(A); T2: ROLLBACK
```
- **读脏数据**：T1第二次读取A时读到了T2修改的值A+10，但T2随后回滚，T1读到的数据是"脏"数据。

**评分标准：** 每题1.5分，正确判断异常类型并说明理由

---

### 第2题（3分）— 可串行化判断

调度序列：
```
T1: Read(A); T2: Read(B); T1: Write(A); T2: Read(A); T1: Read(B); T2: Write(B)
```

**冲突分析：**
- T1:Read(A) → T1:Write(A)：同一事务，无冲突
- T2:Read(B) → T2:Write(B)：同一事务
- T1:Write(A)与T2:Read(A)：冲突操作！（写-读冲突）
- T2:Read(A)在T1:Write(A)之后，T2读到了T1写的值
- T1:Read(B)在T2:Write(B)之前，T1读了T2写之前的值
- T2:Write(B)与T1:Read(B)：冲突操作！（写-读冲突）

**判断：** 交换不冲突的操作次序不能得到串行调度。T1:Write(A)必须在T2:Read(A)之前（T2读到了T1的写），而T2:Write(B)在T1:Read(B)之后，这与T1先于T2的顺序矛盾。该调度**不是冲突可串行化**的。

**评分标准：** 冲突分析正确(1分)、判断结果正确(1分)、理由充分(1分)

---

### 第3题（3分）— 日志恢复

**UNDO：{T2, T3}**
- T2：BEGIN后未COMMIT → UNDO
- T3：BEGIN后未COMMIT → UNDO

**REDO：{T1}**
- T1：BEGIN后已COMMIT → REDO（确保更新写入磁盘）

**理由：**
- T1已提交，需要重做其更新（X：旧10→新20）
- T2未提交，需要撤销其更新（Y：恢复到30）
- T3未提交，需要撤销其更新（Z：恢复到40）

**评分标准：**
- UNDO集合正确：1分
- REDO集合正确：1分
- 理由说明正确：1分

**考点：** 第10章 — 系统故障恢复 | **难度：** 基础

---

**— 试卷C答案完 —**

### 试卷C总评

| 项目 | 内容 |
|------|------|
| 总分 | 100分 ✓ |
| 难度结构 | 基础48% / 中等36% / 较难16% |
| SQL分值 | 31分 |
| 特色 | 逻辑蕴涵、WITH CHECK OPTION、触发器概念、可串行化分析 |
