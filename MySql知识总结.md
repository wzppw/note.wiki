# 如何表方法
1.首先新建一个备份表   CREATE TABLE tbl_ibyahoomapping_temp like tbl_ibyahoomapping;  
2.然后把数据也备份    INSERT into tbl_ibyahoomapping_temp SELECT * from tbl_ibyahoomapping\
3.然后就可以修改数据，如果修改错误，可以对照或者重新进行。\
4.当然，也可以建一个备份库。\
5.条件查询出错时，注意字段内容是否带首位空格\