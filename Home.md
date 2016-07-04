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
  vcolor<-c("#fff200", "#66fc26", "#00bfa5", "#fea821",
            "#9bfd71", "#f50057", "#1cf4d9", "#126a7c", "#f4d411")
 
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


>o<-function(mat.matrix){
  mat<-unname(mat)
  
 
  vcolor<-c("#fff200", "#66fc26", "#00bfa5", "#fea821",
            "#9bfd71", "#f50057", "#1cf4d9", "#126a7c", "#f4d411")
 
  vlabels<-c("asd","zxc","vbn","fgh","rty", "rty","qwe","hjk","wer")
  
  b <- rCharts:::Highcharts$new()
  b$chart(type = "column")
  b$title(text = "")
 vcolor<-c("#fff200", "#66fc26", "#00bfa5", "#fea821",
            "#9bfd71", "#f50057", "#1cf4d9", "#126a7c", "#f4d411")
 
  vlabels<-c("asd","zxc","vbn","fgh","rty", "rty","qwe","hjk","wer")
 
  b$xAxis(categories = vlabels)
  b$yAxis(title = list(text = "Percent"))

for(i in 1:4){
  b$series(data = list(
      list(y = mat[i,1]),
      list(y = mat[i,2]),
      list(y = mat[i,3]),
      list(y = mat[i,4]),
      list(y = mat[i,5]),
      list(y = mat[i,6]),
      list(y = mat[i,7]),
      list(y = mat[i,8]),
      list(y = mat[i,9])
    ), name = 'Law', color=vcolor[i])
  }
b}

>o(l)
```