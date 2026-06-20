# 数据库期末模拟卷B 答案解析

---

## 一、选择题（10×1.5分=15分）

| 题号 | 答案 | 解析 |
|:--:|:--:|------|
| 1 | B | 外模式（子模式/用户视图）描述的是局部数据的逻辑结构，面向具体用户。 |
| 2 | B | 模式—内模式映像定义模式与物理存储的对应关系，修改此映像可实现物理数据独立性。 |
| 3 | D | 除运算(÷)专门用于表达"全部"类查询，如"选修了全部课程的学生"。 |
| 4 | B | LIKE用于模式匹配，'张%'匹配以"张"开头的任意长度字符串。'张_'只匹配"张"后跟恰好一个字符。 |
| 5 | A | COUNT(列名)统计该列非NULL值的行数；COUNT(*)统计所有行（包括全NULL行）。 |
| 6 | B | WITH GRANT OPTION允许被授权者将权限进一步授予其他用户。 |
| 7 | C | 外码值必须等于被引用关系的主码值，或全为NULL（参照完整性）。 |
| 8 | B | 2NF的定义：非主属性完全函数依赖于每一个候选码（无部分依赖）。 |
| 9 | B | 已提交但可能未写入磁盘的事务需要REDO（重做），确保持久性。 |
| 10 | B | 死锁是多个事务循环等待对方释放锁的现象。活锁是先请求者被后请求者不断插队。 |

### 评分标准
- 每题1.5分，与标准答案一致得满分。

### 易错点
- 第7题：外码允许为NULL（除非有NOT NULL约束）。
- 第9题：系统故障恢复中，已提交的事务需要REDO，未提交的需要UNDO。

### 考点与难度
| 题号 | 章节 | 考点 | 难度 |
|:--:|------|------|:--:|
| 1 | 第1章 | 外模式 | 基础 |
| 2 | 第1章 | 数据独立性 | 基础 |
| 3 | 第2章 | 除运算 | 基础 |
| 4 | 第3章 | LIKE模式匹配 | 基础 |
| 5 | 第3章 | COUNT(*) vs COUNT(列名) | 中等 |
| 6 | 第4章 | WITH GRANT OPTION | 基础 |
| 7 | 第5章 | 参照完整性 | 中等 |
| 8 | 第6章 | 2NF | 基础 |
| 9 | 第10章 | REDO | 中等 |
| 10 | 第11章 | 死锁 | 基础 |

---

## 二、简答与概念辨析题（2小题，共10分）

### 第1题（5分）

**答案：**

| 比较维度 | DAC（自主存取控制） | MAC（强制存取控制） |
|---------|-------------------|-------------------|
| 控制权 | 由用户自主决定 | 由系统强制执行 |
| 灵活性 | 灵活，用户可自由授权 | 严格，用户不能传递权限 |
| 安全级别 | 较低（C1/C2级） | 较高（B1级及以上） |
| 实现方式 | GRANT/REVOKE语句 | 安全标签（密级标记） |
| 适用场景 | 一般企业管理系统 | 军事、政府等涉密系统 |

**适用场景举例：**
- **DAC**：公司内部员工管理系统，部门经理可自行决定授权谁查看本部门数据
- **MAC**：军事信息系统，文件标记为"绝密""机密""秘密"，用户必须具有相应或更高密级才能读取

**评分标准：**
- 正确说明DAC和MAC的定义：各1分（共2分）
- 至少列出3点区别：2分
- 各举一个适用场景：1分

**考点：** 第4章 — DAC/MAC | **难度：** 基础

---

### 第2题（5分）

**答案：**

**活锁：** 多个事务请求封锁同一数据对象，系统总是优先批准后请求者，导致先请求的事务永远等待。

**死锁：** 两个或多个事务各自封锁了一些数据，又请求对方已封锁的数据，形成循环等待。

**区别：**
| | 活锁 | 死锁 |
|---|------|------|
| 等待状态 | 事务在等待但有机会执行 | 事务永远无法继续 |
| 成因 | 调度策略不公平 | 资源循环等待 |

**活锁预防：** 采用**先来先服务（FCFS）**策略，按请求时间排序。

**死锁检测：**
- **超时法：** 等待超过时限则认为死锁（简单但可能误判）
- **事务等待图法：** 构造有向图，检测回路，存在回路则判定死锁

**死锁解除：** 选择代价最小的事务撤销，释放其所有锁。

**评分标准：**
- 活锁定义正确：1分
- 死锁定义正确：1分
- 区别说明正确：1分
- 活锁预防措施正确：1分
- 死锁检测方法正确：1分

**考点：** 第11章 — 活锁与死锁 | **难度：** 基础

---

## 三、关系代数题（4小题，共15分）

### 第1题（3分）
$$\pi_{Sno, Sname}(\sigma_{Sbirthdate \geq '2001-01-01'}(Student))$$

**评分标准：** 选择条件正确(1分)、投影正确(1分)、整体正确(1分)

---

### 第2题（4分）
$$\pi_{Sno, Sname}(Student) - \pi_{Sno, Sname}(Student \bowtie SC)$$

或：全部学生减去至少选了一门课的学生。

**评分标准：** 所有学生的投影(1分)、选了课的学生投影(1分)、差运算(1分)、整体正确(1分)

---

### 第3题（4分）
$$\pi_{Sno, Cno}(SC) \div \pi_{Cno}(Course)$$

**语义：** 除运算的结果是那些选课集合包含全部课程的学生学号。

**评分标准：** 被除数正确(2分)、除数正确(1分)、除运算符号正确(1分)

**考点：** 第2章 — 除运算 | **难度：** 较难

---

### 第4题（4分）
$$\pi_{Sno, Sname}(Student \bowtie SC \bowtie \sigma_{Cpno='81001'}(Course))$$

或：

$$\pi_{Sno, Sname}(Student \bowtie \pi_{Sno}(\sigma_{Cpno='81001'}(Course) \bowtie SC))$$

**评分标准：** 正确获取Cpno='81001'的课程(1分)、与SC连接(1分)、与学生连接获取姓名(1分)、投影正确(1分)

---

## 四、SQL综合题（6小题，共31分）

### 第1题（5分）— 建表

```sql
CREATE TABLE SC (
    Sno           CHAR(8),
    Cno           CHAR(5),
    Grade         SMALLINT CHECK (Grade >= 0 AND Grade <= 100),
    Semester      CHAR(5),
    Teachingclass CHAR(8),
    PRIMARY KEY (Sno, Cno),
    FOREIGN KEY (Sno) REFERENCES Student(Sno)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    FOREIGN KEY (Cno) REFERENCES Course(Cno)
        ON DELETE NO ACTION
        ON UPDATE CASCADE
);
```

**评分标准：**
- 数据类型正确：0.5分
- PRIMARY KEY (Sno, Cno)正确：1分
- CHECK(Grade >= 0 AND Grade <= 100)：1分
- FK(Sno)含CASCADE约束：1分（各0.5分）
- FK(Cno)含NO ACTION和CASCADE正确：1分（各0.5分）
- 整体完整：0.5分

---

### 第2题（5分）— 聚合与连接

```sql
SELECT SC.Sno, COUNT(*) AS CourseCount, SUM(Ccredit) AS TotalCredit
FROM SC, Course
WHERE SC.Cno = Course.Cno
  AND Grade IS NOT NULL
GROUP BY SC.Sno
ORDER BY CourseCount DESC;
```

**评分标准：**
- 连接条件正确：1分
- 仅统计有成绩的记录(Grade IS NOT NULL)：1分
- GROUP BY正确：1分
- 聚合函数正确（COUNT和SUM）：1分
- ORDER BY降序：1分

---

### 第3题（5分）— INTERSECT

```sql
SELECT Sno, Sname
FROM Student
WHERE Sno IN (
    SELECT Sno FROM SC WHERE Cno = '81001'
    INTERSECT
    SELECT Sno FROM SC WHERE Cno = '81002'
);
```

**评分标准：**
- 两个子查询分别正确：各1分
- INTERSECT使用正确：1分
- 外层与学生表连接获取姓名：1分
- 整体正确：1分

---

### 第4题（6分）— EXISTS/NOT EXISTS

```sql
SELECT Sno, Sname
FROM Student
WHERE EXISTS (
    SELECT * FROM SC WHERE SC.Sno = Student.Sno AND Cno = '81001'
)
AND NOT EXISTS (
    SELECT * FROM SC WHERE SC.Sno = Student.Sno AND Cno = '81002'
);
```

**评分标准：**
- EXISTS子查询正确（选了81001）：2分
- NOT EXISTS子查询正确（未选81002）：2分
- 两个条件用AND连接：1分
- 整体正确：1分

**易错点：** 写成`WHERE Cno = '81001' AND Cno <> '81002'`，这在语义上是错误的（一个元组只有一个Cno值）。

---

### 第5题（5分）— 相关子查询（中等偏难）

```sql
SELECT Sno, AVG(Grade) AS AvgGrade
FROM SC
GROUP BY Sno
HAVING AVG(Grade) > (
    SELECT AVG(SC2.Grade)
    FROM SC SC2, Student
    WHERE SC2.Sno = Student.Sno
      AND Student.Smajor = (
          SELECT Smajor FROM Student WHERE Sno = SC.Sno
      )
);
```

或等价的更简洁写法：
```sql
SELECT SC.Sno, AVG(SC.Grade)
FROM SC, Student
WHERE SC.Sno = Student.Sno
GROUP BY SC.Sno, Student.Smajor
HAVING AVG(SC.Grade) > (
    SELECT AVG(SC2.Grade)
    FROM SC SC2, Student S2
    WHERE SC2.Sno = S2.Sno
      AND S2.Smajor = Student.Smajor
);
```

**评分标准：**
- 内层子查询求专业平均成绩正确：2分
- HAVING中比较平均成绩正确：1分
- 相关子查询的关联正确：1分
- 整体语句可执行：1分

**考点：** 第3章 — 相关子查询 | **难度：** 较难

---

### 第6题（5分）— 带子查询的UPDATE

```sql
UPDATE SC
SET Grade = Grade * 1.1
WHERE Sno IN (
    SELECT Sno FROM Student WHERE Smajor = 'IS'
)
AND Grade < 60;
```

**评分标准：**
- UPDATE结构正确：1分
- 子查询正确（选出IS专业学生）：1分
- SET Grade = Grade * 1.1正确：1分
- WHERE条件正确（IS专业且<60）：1分
- 整体正确：1分

---

## 五、函数依赖、候选码与范式（2小题，共10分）

### 第1题（5分）

**求(AD)⁺：**
```
初始：{A, D}
由A→B，加入B → {A, B, D}
由A→C，加入C → {A, B, C, D}
由D→E，加入E → {A, B, C, D, E}
由AD→B（B已在闭包中）
(AD)⁺ = {A, B, C, D, E} = U
```

**候选码求解：**
- L类属性（仅出现在FD左侧）：A, D
- 起点：X = {A, D}，计算(AD)⁺ = U，所以AD是一个候选码
- 检查真子集：A⁺ = {A, B, C} ≠ U；D⁺ = {D, E} ≠ U
- 因此AD是**唯一候选码**

**评分标准：** 闭包计算步骤正确(2分)、结果正确(1分)、候选码正确(2分)

---

### 第2题（5分）

**范式分析：**

1. 候选码：AD
2. **主属性：** A, D
3. **非主属性：** B, C, E
4. **检查函数依赖：**
   - A→B：非主属性B部分函数依赖于候选码AD（因为A⊂AD）
     → **违反2NF！**
   - A→C：非主属性C部分函数依赖于候选码AD
   - D→E：非主属性E部分函数依赖于候选码AD
   - AD→B：完全依赖，但A→B已经说明问题

5. **最高范式：1NF**
   - 满足1NF ✓（原子属性）
   - **不满足2NF**：存在非主属性对候选码的部分函数依赖

**不满足2NF的原因：** 非主属性B、C、E都部分依赖于候选码AD（它们实际上只依赖于A或D）。

**分解为3NF：**
- R1(A, B, C)　主码：A
- R2(D, E)　　　主码：D
- R3(A, D)　　　主码：AD（连接R1和R2的桥接关系，无外码需要保留时也可不单独设）

实际上由于A→B和A→C，以及D→E，分解为：
- R1(A, B, C)　主码：A
- R2(D, E)　　　主码：D

**评分标准：**
- 候选码确定正确：1分
- 指出部分函数依赖：1分
- 正确判断为1NF：1分
- 说明不满足2NF的原因：1分
- 分解方案正确：1分

**考点：** 第6章 — 范式判断 | **难度：** 中等

---

## 六、E-R图与关系模式转换（2小题，共10分）

### 第1题（5分）— E-R图

**实体及属性：**
- **医生(Doctor)**：工号(DocID)、姓名(Dname)、职称(Title)、科室(Dept)
- **患者(Patient)**：病历号(PatID)、姓名(Pname)、性别(Sex)、电话(Phone)

**联系：**
- **挂号(Register)**：医生与患者之间1:N联系
  - 联系属性：挂号时间(RegTime)、就诊序号(SeqNo)
  - 1:N方向：一位医生可接诊多位患者，每位患者一次只挂一位医生

**Mermaid图：**
```mermaid
erDiagram
    Doctor ||--o{ Register : "1 N"
    Patient ||--|| Register : "1 1"
    Doctor {
        string DocID PK
        string Dname
        string Title
        string Dept
    }
    Patient {
        string PatID PK
        string Pname
        string Sex
        string Phone
    }
    Register {
        datetime RegTime
        int SeqNo
    }
```

**评分标准：**
- 正确识别医生实体及属性：1分
- 正确识别患者实体及属性：1分
- 正确判定1:N联系：1分
- 正确标注联系属性：1分
- 图形清晰完整：1分

---

### 第2题（5分）— 关系模式转换

1. **Doctor(DocID, Dname, Title, Dept)**
   - 主码：DocID

2. **Patient(PatID, Pname, Sex, Phone)**
   - 主码：PatID

3. **Register(RegID, RegTime, SeqNo, DocID, PatID)**
   - 主码：RegID（或(PatID, RegTime)）
   - 外码：DocID引用Doctor(DocID)
   - 外码：PatID引用Patient(PatID)

**注意：** 1:N联系可以合并到N端（患者端）。但挂号信息的属性较多，独立成关系模式更合理。也可以将DocID和挂号属性合并到Patient关系中（如果每个患者每次只有一个挂号）。

**评分标准：**
- Doctor关系模式正确：1分
- Patient关系模式正确：1分
- Register关系模式正确（含主码和外码）：2分
- 总体转换合理：1分

---

## 七、恢复与并发控制（2小题，共9分）

### 第1题（5分）— 日志恢复

**(1) UNDO/REDO判断：**
- **UNDO：{T3}** — 故障时未提交
- **REDO：{T1, T2}** — T1、T2均已提交，需要重做确保写入磁盘

**(2) T2的更新：**
T2对Y和Z的更新都需要REDO。虽然T2已提交，但介质故障可能使这些更新未能写入磁盘上的数据库文件。装入后备副本后，REDO操作将日志中记录的"更新后的值"重新写入数据库。

**(3) 介质故障恢复更复杂的原因：**
- 需要装入最近的后备数据库副本（重装整个数据库）
- 只靠日志无法恢复，因为数据库文件本身被破坏
- 还需要转储时对应的日志文件
- 恢复时间更长，可能需要DBA手工介入

**评分标准：**
- UNDO/REDO判断正确：2分
- T2更新处理说明正确：1分
- 介质故障复杂性说明：2分

**考点：** 第10章 — 介质故障恢复 | **难度：** 中等

---

### 第2题（4分）— 并发控制

**(1) 分析：**
```
T2: Slock A; Read(A)=50; Unlock A
T1: Slock A; Read(A)=50; Unlock A    ← T1读到A=50
T2: Xlock A; A=50-5=45; Write(A)=45; Unlock A  ← T2写入45
T1: Xlock A; A=50+10=60; Write(A)=60; Unlock A  ← T1写入60！
```
- T2读到的A值是50
- T2最终写入的A值是45
- T1最终写入A=60，覆盖了T2的修改（A=45）

**(2) 是否产生丢失修改：**
**是！** 产生了丢失修改。T2的修改（A=45）被T1的写入（A=60）覆盖了。T1基于旧值50计算，覆盖了T2基于50计算的结果45。

**(3) 两段锁协议检查：**
上述调度**不满足两段锁协议**。因为事务在释放了S锁后又申请了X锁（T2: Slock→Unlock→Xlock），Unlock后不应再申请新锁。

**修改为满足2PL：**
```
T2: Slock A; Read(A); Xlock A; A=A-5; Write(A); Unlock A; COMMIT
T1: Slock A; Read(A); Xlock A; A=A+10; Write(A); Unlock A; COMMIT
```

**评分标准：**
- 正确分析T2读值和写值：1分
- 正确判断丢失修改并说明：1分
- 判定不满足2PL并说明理由：1分
- 给出正确的2PL调度：1分

**考点：** 第11章 — 丢失修改/2PL | **难度：** 中等

---

**— 试卷B答案完 —**

### 试卷B总评

| 项目 | 内容 |
|------|------|
| 总分 | 100分 ✓ |
| 难度结构 | 基础52% / 中等34% / 较难14% |
| SQL分值 | 31分 |
| 第2+3章合计 | 46分（46%） |
| 特色 | 除运算、INTERSECT、级联约束、介质故障恢复 |
