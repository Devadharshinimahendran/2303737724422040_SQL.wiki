1)
CREATE TABLE student(
id INT PRIMARY KEY,
name VARCHAR(30),
gpa DECIMAL(3,2)
);
<img width="959" alt="sql1" src="https://github.com/user-attachments/assets/bd5311ec-f7c4-41c6-b722-a0f3e66b4e34">

2)
CREATE TABLE student(
id INT PRIMARY KEY,
name VARCHAR(30),
gpa DECIMAL(3,2)
);

insert into student values(1,"deva",8.9);
insert into student values(2,"Laks",9.9);
insert into student values(3,"Swathi",8.8);
insert into student values(4,"Sai",9.9);
<img width="856" alt="sql2" src="https://github.com/user-attachments/assets/644934fe-cbe5-4ad2-9548-67dc6fa6daaa">

3)
insert into student(id,name) values(5,"Surya");
<img width="956" alt="sql3" src="https://github.com/user-attachments/assets/a0df064e-9b9c-4183-82b4-97414ae4725d">

4)
CREATE TABLE student(
id INT PRIMARY KEY,
name VARCHAR(30),
gpa DECIMAL(3,2)
);

insert into student values(1,"deva",8.9);
insert into student values(2,"Laks",9.9);
insert into student values(3,"Swathi",8.8);
insert into student values(4,"Sai",9.9);

insert into student(id,name) values(5,"Surya");
select * from student;
select id,name FROM student;
alter table  student ADD department VARCHAR(10);
<img width="960" alt="SQL4" src="https://github.com/user-attachments/assets/46f62bf3-c439-44ae-8a8b-8c7ea616a20e">

5)
create table employee(
  emp_id INT PRIMARY KEY,
  ename VARCHAR(30),
  job_desc VARCHAR(20),
  salary INT
  );
insert into employee values(1,"deva","admin",1000000);
insert into employee values(2,"Laks","manager",2500000);
insert into employee values(3,"Swathi","sales",1300000);
insert into employee values(4,"Sai","sales",2000000);
insert into employee values(5,"Surya","hr",3500000);
insert into employee values(6,"bharani","admin",1000000);
insert into employee values(7,"ashmi","manager",2500000);
insert into employee values(8,"vishnu","sales",1300000);
insert into employee values(9,"gayu","sales",2000000);
insert into employee values(10,"abi","admin",1000000);
<img width="960" alt="{A6B66E4A-711F-4CB9-8C39-68F3D0ECA154}" src="https://github.com/user-attachments/assets/ba7e6287-0899-4d8a-987e-b0fcad766fbf">

6)
select * from employee where ename="Surya";
select * from  employee where ename<>"Surya";
<img width="960" alt="1 1" src="https://github.com/user-attachments/assets/cf5f56cb-7f9e-4169-baa9-541ca69e735d">

7)
select * from employee where salary>2000000;
select * from employee where salary<2500000 AND job_desc="hr";
<img width="960" alt="1 2" src="https://github.com/user-attachments/assets/affbc461-48f6-4a50-8537-46c540fd47f4">

8)
select * from employee where job_desc IN ("hr","sales");
<img width="960" alt="1 3" src="https://github.com/user-attachments/assets/f68445f4-1849-4a93-9a28-58e758ba4420">

9)
select * from employee where job_desc NOT IN ("hr","sales");
<img width="960" alt="{FD09EFB5-D639-4D46-BCFE-261908225D24}" src="https://github.com/user-attachments/assets/69257437-f341-4386-8834-f83584431870">

10)
select * from employee where SALARY BETWEEN 2000000 and 3500000;
<img width="960" alt="{3AE62F51-2A9D-44AA-9EE6-91FC4F105B05}" src="https://github.com/user-attachments/assets/2cdd0604-1b73-429a-800c-5257429a256c">

11)
select * from employee where SALARY BETWEEN 2000000 and 3500000;
<img width="960" alt="{3AE62F51-2A9D-44AA-9EE6-91FC4F105B05}" src="https://github.com/user-attachments/assets/c5751640-a43f-468f-ba56-328c7babf170">


12)
select * from employee where ename like 'S%';
<img width="960" alt="{DBCB57D9-0093-4552-A8A8-CD594358EB17}" src="https://github.com/user-attachments/assets/5033285e-5484-4064-862f-203d81766652">

13)
select * from employee where ename  not like 'S%';
<img width="960" alt="{73736AFB-99BB-4187-8263-C7342468F5C6}" src="https://github.com/user-attachments/assets/7d94bca0-cdee-469f-8415-b17493552cb8">


14)
select * from employee where ename like '%i%';
<img width="960" alt="{3E8B29EC-ED5F-47D1-AD64-2FFF7FA8927E}" src="https://github.com/user-attachments/assets/1eaadb50-1a6d-48d5-9e97-24e7ad228205">


15)
select * from employee where ename like '__I%';
<img width="960" alt="{CF071D7B-0255-468D-85CA-D42370BC8B15}" src="https://github.com/user-attachments/assets/2b9bd68f-2fdd-46f5-b6ba-42921544b15f">


17)
update employee set job_desc="ANALYST";
<img width="960" alt="{9447A60F-E33B-4F16-B4C3-7565C74D26E2}" src="https://github.com/user-attachments/assets/5cd69b5c-2ce3-4741-aaa9-e752faa14e53">

18)
select * from employee
limit 5;
<img width="960" alt="{47C785AB-0241-407D-ADA5-48D590ECDDA5}" src="https://github.com/user-attachments/assets/8eb61f03-51e2-43e3-894d-1b3ee9095e2f">


19)
delete from employee where emp_id=10;
<img width="960" alt="{3F5CF0B9-7F89-4C15-960B-2A5608C201FE}" src="https://github.com/user-attachments/assets/3bf29037-7505-404c-a0e9-c68bd53e9f2d">


*Distinct and Order by*

20)
select distinct job from employee;
<img width="960" alt="{77323F9E-B50B-412F-92B1-71E307B0247C}" src="https://github.com/user-attachments/assets/afc11f0d-baf0-4448-b10a-d8513595d41c">

21)
select * from employee
order by ename;
<img width="960" alt="{230A6381-C67E-4420-847B-06A1E2F7D97E}" src="https://github.com/user-attachments/assets/51354790-9fc1-4257-b08c-5efd7f643ffb">

22)
select * from employee
order by salary desc;
<img width="960" alt="{FBF45D0E-12B8-49E0-B8D2-476B9BA9F017}" src="https://github.com/user-attachments/assets/1e417784-6155-4ba0-854b-fc879764a85e">

23)
select * from employee
order by salary ,job;
![Screenshot 2024-11-03 162842](https://github.com/user-attachments/assets/058e9ca4-57ee-4c3b-b2e7-f3407209bab6)

24)
select * from employee
where job="Manager"
order by salary;
<img width="960" alt="{6A114DFC-69DA-40C2-BC6D-F78672FC8B10}" src="https://github.com/user-attachments/assets/7a528197-6190-436f-a75d-73763c2e889c">

25)
select * from employee
order by job;
<img width="960" alt="{4621E8E1-949B-48EC-9706-B7984FF4ECC1}" src="https://github.com/user-attachments/assets/8497b211-26e0-4c69-bcf4-d004efd95c71">

26)
select * from employee
order by (case job
         when "manager" THEN 1
         WHEN "hr" THEN 2
         WHEN "sales" THEN 3
         WHEN "admin" THEN 5
         ELSE 10
         END);
![Uploading {50DFFBE2-8BEA-4535-B323-F48F6522A118}.png…]()

27)
select * from employee
order by (case job
         when "manager" THEN 1
         WHEN "hr" THEN 2
         WHEN "sales" THEN 3
         WHEN "admin" THEN 5
         ELSE 10
         END),ename;
<img width="960" alt="{EAFF6491-3BE5-470E-B1C9-852684932B3F}" src="https://github.com/user-attachments/assets/d5b1a2f8-0299-4f96-b0d0-1bda49387159">

*FUNCTIONS IN SQL*
*Aggregate functions*

28)
select count(*) from employee;
<img width="960" alt="{8D1B8701-2F97-47D8-9A51-FC330DF9F4B2}" src="https://github.com/user-attachments/assets/c786ce23-d833-4782-9886-e5f0587f4ccf">

29)
select count(*)total_employees from employee;
<img width="960" alt="{0E4AC0C8-C2CA-4E32-9633-14B4468B13D1}" src="https://github.com/user-attachments/assets/fb4efaa0-2510-4626-a6e1-c09e9ce21211">

30)
select COUNT(*)TOTAL_sales from employee
where job="sales";
<img width="960" alt="{6027DCEB-67E1-4F6C-92B9-405C345877EA}" src="https://github.com/user-attachments/assets/905e3af2-04d0-44c0-be7b-e105a3e57cc7">

31)
select avg(salary) from employee 
where job="hr";
<img width="960" alt="{E7C35C64-CE69-434C-955C-92CA9F1BDC80}" src="https://github.com/user-attachments/assets/3281a91e-534f-4b56-9710-9da453262403">

32)
select sum(salary) from employee 
where job="Manager";
<img width="960" alt="{DDE37574-E0EC-440E-BC3C-93BD1B458E7A}" src="https://github.com/user-attachments/assets/c5b61b24-0b2b-42e8-b0e5-366954b66dfa">

33)
select max(salary) from employee;
<img width="960" alt="{E59598A4-969D-4489-9FCD-1454E7CA4B68}" src="https://github.com/user-attachments/assets/6422b49f-b115-4ba3-9b96-0e001ecf07fb">

34)
select min(salary) from employee;
<img width="960" alt="{23DD431F-76A4-473E-8270-AD155518ECA8}" src="https://github.com/user-attachments/assets/8080d63d-75de-4644-96ba-fdcb6f852cb0">

*String functions*

35)
select ename,format(salary,0) salary from employee;
<img width="960" alt="{0BE7A888-0BC3-47C7-ABC5-82A3E9A92EB9}" src="https://github.com/user-attachments/assets/d319a48b-6434-4fc1-a1a1-bd5b5898264f">

36)
select ucase(ename) name,salary from employee;

37)
select ename,char_length(ename) char_count from employee;

38)
select ename,concat("Rs",salary) from employee;

39)
select ename,left(job,3) from employee;

*DATE AND Date functions in sql*

40)
alter table employee add column hire_date date;
<img width="960" alt="{F2209CBB-8100-4A4A-AB27-BA73F2CA792E}" src="https://github.com/user-attachments/assets/2d88625d-eead-4cc7-acf9-d5974bc4053b">

41)
update employee set hire_date="2005-08-18";
<img width="960" alt="{3AD6585C-4A5A-49FD-83EC-8DC9FDA78499}" src="https://github.com/user-attachments/assets/0eaeccb6-710f-4545-b1cd-1ac612225e9d">

42)
update employee set hire_date="2017-01-11"
where job="Manager";
![Screenshot 2024-11-03 172342](h
<img width="960" alt="{4A73A568-A14F-4A48-A4C2-0F82AFEA52BA}" src="https://github.com/user-attachments/assets/3cc9d969-1c07-432f-bbe3-1da297e63c45">

43)
select now();
to display current time

44)
select date();
<img width="960" alt="{681B77FD-B041-46C3-B487-5EF1CE0991F5}" src="https://github.com/user-attachments/assets/7f16751b-4b23-48a1-a316-41d1f40ea860">

45)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year

46)
select datediff(curdate(),"2017-01-11");

47)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";

*GROUP BY AND HAVING*

48)
select job,avg(salary) from employee group by job;
<img width="960" alt="{AD2C2C9D-450B-42FD-916F-6233A96BBA1C}" src="https://github.com/user-attachments/assets/3d840874-75ca-4058-8445-8a17e7bcf304">

49)
select job,count(emp_id) from employee group by job;
<img width="960" alt="{BBB2B146-00F8-43AF-AE7A-F88EC9DC4624}" src="https://github.com/user-attachments/assets/ef52a6e5-9f12-4cae-9143-5d63bf06be91">

50)
select job,salary from employee group by job;
<img width="960" alt="{283355C0-2174-45E5-961D-D8E07F464336}" src="https://github.com/user-attachments/assets/8babc5ba-cee2-45b1-9817-9e1f3af61c5a">

50)
select job,ename from employee group by job;
<img width="960" alt="{8A2DCC7D-23B6-4814-BD3E-5ECE626DCAA1}" src="https://github.com/user-attachments/assets/b8bdf934-d992-4b20-8a49-fd75e3b1bc65">

51)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;
<img width="960" alt="{66298963-0060-4A20-8FE1-73ABC2B85263}" src="https://github.com/user-attachments/assets/2c0b34fe-49d1-4c84-8311-04033fd325e5">

52)
select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job;
<img width="960" alt="{CB33E623-3320-4A5A-BC9A-A65DFCDE9BCD}" src="https://github.com/user-attachments/assets/4ed8a074-a25e-41be-9817-7e94fc87a751">

53)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
<img width="960" alt="{5E00AC64-A351-4DBD-9003-F5A6B56FECC0}" src="https://github.com/user-attachments/assets/21ba8b71-3357-44d3-ab84-67eed1a02c2f">

*Constraints*

54)
create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
<img width="960" alt="{410D16C2-DCB3-48DF-92AD-347335A7944F}" src="https://github.com/user-attachments/assets/7d0c51b3-7bcb-4b6e-bc99-a739f4b7b2ba">

55)
alter table employee
modify ename varchar(30) not null;

56)
alter table employee
alter job set default 'unassigned';

57)
alter table employee
alter job drop default;

58)
alter table employee
add constraint check_salary check (salary>50000);

*FOREIGN KEY*
59)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');

<img width="960" alt="{952AFEF7-415E-4D4F-A46C-F821A955AA75}" src="https://github.com/user-attachments/assets/683229f1-0296-4f35-8709-6c6fa84e3984">

60)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Priya','Teacher',55000,2);
insert into employee values(2,'Deva','Engineer',80000,3);
insert into employee values(3,'Mathi','HR',90000,1);
insert into employee values(4,'Pooja','CEO',95000,2);
insert into employee values(5,'Preethi','Manager',58000,3);
insert into employee values(6,'Dharshini','Dentist',60000,1);
insert into employee values(7,'Sneha','HR',85000,2);
insert into employee values(8,'Rithani','Professor',92000,3);
insert into employee values(9,'Shree','Manager',57000,2);
insert into employee values(10,'Swetha','CEO',95000,3);

<img width="960" alt="{977683BC-9A32-4347-BB96-740F83D0E1A8}" src="https://github.com/user-attachments/assets/7f3f841b-ff36-4998-8c17-99e1143462a0">*INDEX*

61)
create index name_index on employee(ename);
creating index

62)
alter table 
drop index name_index;

*ON DELETE*

63)
delete from Branch where branch_id=2;

<img width="960" alt="{7E6B5B75-9043-4FEE-B7D3-8EB50E4CEF4A}" src="https://github.com/user-attachments/assets/957f6921-4f21-4b94-9c22-b0ef341041d4">


*JOINS*
64)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
<img width="960" alt="{3FC9BD27-2185-4CD3-9BDC-C3673085343F}" src="https://github.com/user-attachments/assets/acd097b5-d385-4ff0-a1ed-a469aed28aa6">


65)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

<img width="960" alt="{E018BAB3-5963-4769-9761-CCA5D1CB4F12}" src="https://github.com/user-attachments/assets/b27899b7-2e77-4bef-b1b0-169eb4a0ec01">

66)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

![Screenshot 2024-11-03 201222](https://github.com/user-attachments/assets/826d3ab9-0e34-4346-b0ac-db7e8a268c27)

67)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;

<img width="960" alt="{B7CF5B55-143D-4CDA-B862-9BF275CDDFA5}" src="https://github.com/user-attachments/assets/82903a3a-c260-49d2-91d9-a89010df58c2">

68)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;

<img width="960" alt="{F544FC5F-F587-4172-86DD-B0FC90C90F51}" src="https://github.com/user-attachments/assets/6acdc9fb-ac69-4815-a721-90937a4904fc">

*SubQueries,exists,Any,All*

69)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');


70)
select * from employee
where salary=(select min(salary) from employee);
<img width="960" alt="{67E94128-2C55-4216-BB54-263644975912}" src="https://github.com/user-attachments/assets/dc75cb7a-b5fd-4e2b-a336-3cceaae067b0">

71)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);


<img width="960" alt="{F1F53DDF-A501-4B02-B758-DCABBF53CA82}" src="https://github.com/user-attachments/assets/242463d7-d1e6-4334-a2fc-ccddc23f6302">

72)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);

73)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");

*VIEWS*

74)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;

<img width="960" alt="{644DB6AC-099B-463C-B07B-8A8171BFD6C8}" src="https://github.com/user-attachments/assets/1d66717a-cfb9-4e8f-bc8c-93d53f113bc3">
75)
select * from emp_br
where job ="manager";

<img width="960" alt="{5C4232E2-EEF6-45FA-96DE-00502F720244}" src="https://github.com/user-attachments/assets/3edb4919-1b58-4809-b281-482e5d476055">

76)
drop view emp_br;
















