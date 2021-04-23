# Welcome to the Loan-Defaulters wiki!

`library('naivebayes')`

package 㤼㸱naivebayes㤼㸲 was built under R version 3.6.3naivebayes 0.9.7 loaded

'library('pROC')'

package 㤼㸱pROC㤼㸲 was built under R version 3.6.3Type 'citation("pROC")' for a citation.

Attaching package: 㤼㸱pROC㤼㸲

The following objects are masked from 㤼㸱package:stats㤼㸲:

cov, smooth, var

'library('class')
library('rpart')'

'train_indessa <- read.csv("~/R/ML_Artivatic_dataset/train_indessa.csv", stringsAsFactors=FALSE)
summary(train_indessa)'

'term_total = train_indessa$term term_num = c()
for (t in term_total) {
  term_num = c(term_num, as.integer(substr(t,1,2)))
}'

'home_own = c()
for (h in train_indessa$home_ownership) {
  if (h == "ANY") {
    o = 1
  } else if (h == "MORTGAGE") {
    o = 2
  } else if (h == "NONE") {
    o = 3
  } else if (h == "OTHER") {
    o = 4
  } else if (h == "OWN") {
    o = 5
  } else {
    o = 6
  }
  home_own = c(home_own, o)
}'

'ver_status = c()
for (v in train_indessa$verification_status) {
  if (v == "Not Verified") {
    s = 1
  } else if (h == "Source Verified") {
    s = 2
  } else {
    s = 3
  }
  ver_status = c(ver_status, s)
}'

'train_indessa$delinq_2yrs[is.na(train_indessa$delinq_2yrs)] <- 0'

'train_indessa$inq_last_6mths[is.na(train_indessa$inq_last_6mths)] <- 0'

'train_indessa$mths_since_last_delinq[is.na(train_indessa$mths_since_last_delinq)] <- 0'

'train_indessa$mths_since_last_record[is.na(train_indessa$mths_since_last_record)] <- 0'

'train_indessa$open_acc[is.na(train_indessa$open_acc)] <- 0'

'train_indessa$pub_rec[is.na(train_indessa$pub_rec)] <- 0'

'train_indessa$revol_util[is.na(train_indessa$revol_util)] <- 0'

'train_indessa$total_acc[is.na(train_indessa$total_acc)] <- 0'

'train_indessa$collections_12_mths_ex_med[is.na(train_indessa$collections_12_mths_ex_med)] <- 0'

'train_indessa$mths_since_last_major_derog[is.na(train_indessa$mths_since_last_major_derog)] <- 0'

'app_type = c()
for (a in train_indessa$application_type) {
  if (a == "INDIVIDUAL") {
    t = 1
  } else {
    t = 2
  }
  app_type = c(app_type, t)
}'

'l_week_pay = train_indessa$last_week_pay
l_w_p = c()
for (l in l_week_pay) {
  n = nchar(l)
  l_w_p = c(l_w_p, as.integer(substr(l,1,n - 7)))
}
l_w_p[is.na(l_w_p)] <- 0'

'gra = train_indessa$grade
gd = c()
for (g in gra) {
  if (g == "A") {
    d = 1
  } else if (g == "B") {
    d = 2
  } else if (g == "C") {
    d = 3
  } else if (g == "D") {
    d = 4
  } else {
    d = 5
  }
  gd = c(gd, d)
}'

'train_indessa$acc_now_delinq[is.na(train_indessa$acc_now_delinq)] <- 0'

'train_indessa$tot_coll_amt[is.na(train_indessa$tot_coll_amt)] <- 0'

'train_indessa$tot_cur_bal[is.na(train_indessa$tot_cur_bal)] <- 0'

'summary(train_indessa$tot_cur_bal)'

''