csv:<br/>
id, name, name_party, yes_count, no_count, not_count, absent_count<br/><br/>
Ex.:<br/>
0, Закон про люстрацію, Блок Петра Порошенка, 123, 0, 1, 0<br/>
0, Закон про люстрацію, Опозиційний блок, 20, 1, 5, 7<br/>
1, Закон про підвищення стипендії, Народний фронт, 0, 100, 20, 3<br/>





```
Прорисовка рекомендаций

>f<-function(VF.matrix,VA.matrix,UV.vector) // принимает на вход матрицу голосов за, матрицу голосов против и как проголосовал юзер. в матрицах строки - это номера фракций, столбцы - номера законов. на пересечении - процент за или против, в зависимости от матрицы. UV по кол-ву элементов совпадает с кол-вом законов. Выглядит, как вектор, состоящий из 1, если голос за, и 0, если против.
{
  vote_for<-VF // все это дело считывается
  vote_against<-VA
  user_vote<-UV
  mat <-  (t(VF) * UV )  +   (t(VA) * ! UV )// t() - транспонирует матрицу. это нужно, поскольку умножаем ее на 
вектор. в mat получаем матрицу (она транспонирована, поэтому строки - номера законов, столбцы - номера фракций). 
на пересечении процент за или против, в зависимости от того, как голосовал юзер.
 
  data<-unname(apply( mat , 2 , mean)) // unname - надо разименовать данные. apply - функция, которая будет 
выполнять какое-то действие с нашими данными: mat - наши данные, 2 - действия для столбцов (если бы 1 - для 
строк), mean - считает среднее.

  a <- rCharts:::Highcharts$new()
  a$chart(type = "column")
  a$title(text = "Recommendation")
 vcolor<-c("#caf2f1", "#a7e5ef", "#66d1e4", "#50cbe0",
            "#3ac4dc", "#26bdd7", "#22aac1", "#1e97ac", "#1b8496")
 
  vlabels<-c("asd","zxc","vbn","fgh","rty", "rty","qwe","hjk","wer")
 
  a$xAxis(categories = vlabels)
  a$yAxis(title = list(text = "Percent"))
  a$series(data = list(
    list(y = data[1], color = vcolor[1]),
    list(y = data[2], color = vcolor[2]),
    list(y = data[3], color = vcolor[3]),
    list(y = data[4], color = vcolor[4]),
    list(y = data[5], color = vcolor[5]),
    list(y = data[6], color = vcolor[6]),
    list(y = data[7], color = vcolor[7]),
    list(y = data[8], color = vcolor[8]),
    list(y = data[9], color = vcolor[9])
  ), name = 'Percent of appropriation', color="white")
  a
  }

>f(VF,VA,UV)


Прорисовка, как проголосовали

Тут все аналогично. Только график рисуется немного по-другому
>g<-function(VF.matrix,VA.matrix,UV.vector){
  vote_for<-VF
  vote_against<-VA
  user_vote<-UV
  mat <-  (t(VF) * UV )  +   (t(VA) * ! UV )
  return(mat)
}

>l=g(VF,VA,UV)


>o<-function(l.matrix){
  mat<-unname(l)
  
 
 vcolor<-c("#caf2f1", "#a7e5ef", "#66d1e4", "#50cbe0",
            "#3ac4dc", "#26bdd7", "#22aac1", "#1e97ac", "#1b8496")
 
  vlabels<-c("asd","zxc","vbn","fgh","rty", "rty","qwe","hjk","wer")
  
 b <- rCharts:::Highcharts$new()
  b$chart(type = "column")
  b$title(text = "")
 vlaws<-c("law 1","law 2","law 3","law 4")
  b$xAxis(categories = vlaws)
  b$yAxis(title = list(text = "Percent"))
len=length(vlabels)
for(i in 1:len){
  b$series(data = list(
      list(y = mat[1,i]),
      list(y = mat[2,i]),
      list(y = mat[3,i]),
      list(y = mat[4,i])
    ), name = vlabels[i], color=vcolor[i])
  }
b}
>o(l)
```