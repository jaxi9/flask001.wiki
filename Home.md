#首先导入sqlalchemy.create_engine
#输入配置信息（服务器ip，端口号，数据库名，账户，密码）
#传递一个满足某种格式的字符串
#dialect+driver://username:password@host:port/database?charset=utf8

#dialect：数据库的实现，比如MySQL、PostgreSQL、SQLite，并且转换成小写。
#driver：Python对应的驱动，python3对应sqlalchemy,python2对应MySQLdb。
#username：连接数据库的用户名
#password：连接数据库的密码
#host：连接数据库的域名
#创建数据库引擎
#创建连接

# 一：创建数据库连接
from sqlalchemy import create_engine
​
#准备连接数据库基本信息
# 代表哪一台计算机，ip地址是多少
HOSTNAME = '127.0.0.1'
# 端口号
PORT = '3306'
# 数据库的名字，连接那个数据库
DATABASE = 'first_sqlalchemy'
# 数据库的账号和密码
USERNAME = 'root'
PASSWORD = 'root'
# 按照要求组织成一定的字符串
DB_URI = 'mysql+pymysql://{username}:{pwd}@{host}:{port}/{db}?charset=utf8'\
    .format(username =USERNAME,pwd = PASSWORD,host = HOSTNAME,port=PORT,db = DATABASE)
# 创建数据库引擎
engine = create_engine(DB_URI)
# 创建连接,如果运行之后，输入1则连接成功
with engine.connect()as con:
    rs = con.execute('SELECT 1')
    print (rs.fetchone())

#二 原生标准数据库的创建如下：
from sqlalchemy import create_engine
from constants import DB_URI
#连接数据库
engine = create_engine(DB_URI,echo=True)
# 使用with语句连接数据库，如果发生异常会被捕获
with engine.connect() as con:
    # 先删除users表
    con.execute('drop table if exists authors')
    # 创建一个users表，有自增长的id和name
    con.execute('create table authors(id int primary key auto_increment,'name varchar(25))')
    # 插入两条数据到表中
    con.execute('insert into persons(name) values("abc")')
    con.execute('insert into persons(name) values("xiaotuo")')
    # 执行查询操作
    results = con.execute('select * from persons')
    # 从查找的结果中遍历
    for result in results:
        print(result)
#改进后用映射如下的操作。。。。。。。。。。


# 需求：创建好一个ORM类模型,并且映射到指定的数据库中成为表
​
# 1、用`declarative_base`根据`engine`创建一个ORM基类Base。
​
Base = declarative_base(engine)
​
# 2、用这个`Base`类作为基类来写自己的ORM类。要定义`__tablename__`类属性，来指定这个模型映射到数据库中的表名。
​
class Person(Base):
​
    __tablename__ = 't_person'
​
# 3、在这个ORM模型中创建一些属性，来跟表中的字段进行 一一 映射。这些属性必须是sqlalchemy给我们提供好的数据类型
​
    id = Column(Integer,primary_key=True,autoincrement= True)
​
    # nullable = True  可以为空
​
    name = Column(String(50),nullable=False)
​
    age = Column(Integer)
​
    country = Column(String(50))
​  # 后加入的nick项
​
    nick = Column(String(20))
​
# 4、使用`Base.metadata.create_all()`来将模型映射到数据库中
​
# Base.metadata.create_all()
​
# 注意点：一旦使用`Base.metadata.create_all()`将模型映射到数据库中后，即使改变了模型的字段，也不会重新映射了。
# 解决方法：先将表全部删除之后再创建新的表
# 将Base上的ORM类模型对应的数据表都删除
Base.metadata.drop_all()
# 创建Base上的ORM类到数据库中成为表
Base.metadata.create_all()


'''
    需求2：crud的操作
        0、前提：获取到根数据库，进行会话的对象 
        1、对表，添加数据
        2、查询表数据
        3、修改表，指定行数据
        4、删除表数据
'''
# 获取到根数据库，进行会话的对象 ，构建session对象，所有的所有和数据库的ORM操作都必须通过一个叫做`session`的会话对象来实现
# Session = sessionmaker(engine)
# session = Session()
#  下一行代码相当于上两行
session = sessionmaker(engine)()
​
# 1、对表，添加数据  session.add() session.add_all([])
p = Person(name='MGorz',age =18,country ='China',nick='诚哥')
session.add(p) # 一次只能插入一条数据
session.commit()
# 添加多条数据 
p2 = Person(name='Mrz',age =18,country ='China',nick='ha')
p3 = Person(name='MGz',age =18,country ='China',nick='e')
session.add_all([p2,p3])
session.commit()
​
# 2、查询表中数据
# 2.1   全表查询  ()中填类名,
ps = session.query(Person).all()
for p in ps :
    print(p)
# 2.2   条件查询    filter_by
# filter_by(),括号中填入想查询的。
ps = session.query(Person).filter_by(name = "MGorz").all()
for p in ps :
    print(p)
# 2.3   条件查询    filter
# 注意和filter_by的区别
ps = session.query(Person).filter(Person.name == "MGorz").all()
for p in ps :
    print(p)
# 2.4   条件查询    get
ps = session.query(Person).get(2)
print(ps)
# 2.5   条件查询    first
ps = session.query(Person).first()
print(ps)
​
# 3、修改制定行数据
person = session.query(Person).first()
print(person)
# 修改表数据，对象.属性 = '   '
person.name = 'hahaha'
# 别忘记要提交哦~
session.commit()
# 4、删除表数据
person = session.query(Person).get(3)
print(person)
session.delete(person)
session.commit()


#数据库表字段的定议及导入

# 依次导入常用的数据类型

from sqlalchemy import create_engine, Column, Integer, String,Float,DECIMAL,Boolean,Date,DateTime,Time,Text,Enum
​
# 从sqlalchemy的方言模块dialects导入mysql专有的LONGTEXT,长文本类型
from sqlalchemy.dialects.mysql import LONGTEXT
​
# 在python3.x中有enum模块
import enum
​
#导入时间了
from datetime import datetime,date,time
​
​
# 用`declarative_base`根据`engine`创建一个ORM基类。
from sqlalchemy.ext.declarative import declarative_base
​
# 引入创建py和数据库连接的sessionmaker函数
from sqlalchemy.orm import sessionmaker













