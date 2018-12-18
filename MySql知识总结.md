# 如何表方法
1.首先新建一个备份表   CREATE TABLE tbl_ibyahoomapping_temp like tbl_ibyahoomapping;  
2.然后把数据也备份    INSERT into tbl_ibyahoomapping_temp SELECT * from tbl_ibyahoomapping\
3.然后就可以修改数据，如果修改错误，可以对照或者重新进行。\
4.当然，也可以建一个备份库。\
5.条件查询出错时，注意字段内容是否带首位空格\
6.use命令可以让我们来使用数据库。\
  use命令格式： use <数据库名>;例如，如果xhkdb数据库存在，尝试存取它： mysql> use xhkdb;屏幕提示：Database changed\
  use 语句可以通告MySQL把db_name数据库作为默认（当前）数据库使用，用于后续语句。该数据库保持为默认数据库，直到语段的结尾，或者直到出 
  现下一个不同的use语句：\
   mysql> USE db1;\
   mysql> SELECT COUNT(*) FROM mytable;   # selects from db1.mytable\
   mysql> USE db2;\
   mysql> SELECT COUNT(*) FROM mytable;   # selects from db2.mytable\
 使用USE语句为一个特定的当前的数据库做标记，不会阻碍您访问其它数据库中的表。下面的例子可以从db1数据库访问author表，并从db2数据库访问 
 editor表：\
    mysql> USE db1;\
    mysql> SELECT author_name,editor_name FROM author,db2.editor WHERE author.editor_id = db2.editor.editor_id;\
 连接以后怎么退出？其实，不用退出来，use 数据库后，使用show databases就能查询所有数据库，如果想跳到其他数据库，用use 其他数据库名字
  就可以了。