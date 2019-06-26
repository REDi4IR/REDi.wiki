## 分析対象データ

### path
/home/data/export/current/

### files
| year | file name | file size | lines count | export date |
|:--|:--|--:|--:|:--:|
|1981|citecited_1981.csv|13M|109688|2017/07/27|
|1982|citecited_1982.csv|70M|629426|2017/07/27|
|1983|citecited_1983.csv|150M|1361203|2017/07/27|
|1984|citecited_1984.csv|232M|2104538|2017/07/27|
|1985|citecited_1985.csv|319M|2896900|2017/07/27|
|1986|citecited_1986.csv|382M|3482975|2017/07/27|
|1987|citecited_1987.csv|452M|4122966|2017/07/27|
|1988|citecited_1988.csv|522M|4782592|2017/07/27|
|1989|citecited_1989.csv|584M|5357428|2017/07/27|
|1990|citecited_1990.csv|657M|6034467|2017/07/27|
|1991|citecited_1991.csv|733M|6749861|2017/07/27|
|1992|citecited_1992.csv|810M|7472652|2017/07/27|
|1993|citecited_1993.csv|885M|8188227|2017/07/27|
|1994|citecited_1994.csv|974M|8999641|2017/07/27|
|1995|citecited_1995.csv|1.1G|9890488|2017/07/27|
|1996|citecited_1996.csv|1.2G|11280121|2017/07/27|
|1997|citecited_1997.csv|1.3G|11973085|2017/07/27|
|1998|citecited_1998.csv|1.4G|12852619|2017/07/27|
|1999|citecited_1999.csv|1.5G|13593377|2017/07/27|
|2000|citecited_2000.csv|1.6G|14469119|2017/08/31|
|2001|citecited_2001.csv|1.6G|15104855|2017/08/31|
|2002|citecited_2002.csv|1.7G|16062646|2017/08/31|
|2003|citecited_2003.csv|1.9G|17295158|2017/08/31|
|2004|citecited_2004.csv|2.0G|18803772|2017/08/31|
|2005|citecited_2005.csv|2.2G|20344101|2017/08/31|
|2006|citecited_2006.csv|2.4G|22450904|2017/08/31|
|2007|citecited_2007.csv|2.6G|24567098|2017/08/31|
|2008|citecited_2008.csv|2.9G|27191649|2017/08/31|
|2009|citecited_2009.csv|3.2G|29508165|2017/08/31|
|2010|citecited_2010.csv|3.4G|31784680|2017/08/31|
|2011|citecited_2011.csv|3.7G|35061789|2017/08/31|
|2012|citecited_2012.csv|4.1G|38379858|2017/08/31|
|2013|citecited_2013.csv|4.4G|41788973|2017/08/31|
|2014|citecited_2014.csv|4.0G|37302524|2017/08/31|
|2015|citecited_2015.csv|5.0G|47382527|2017/08/31|
|2016|citecited_2016.csv|5.1G|48441268|2017/08/31|
|total|-|65.1G|607821340|-|

### cypher query
```
↓ 1981-2016でloop

MATCH (cited:source)<-[r:reference]-(cite:source)
 WHERE cite.pubyear = "%d" AND cite.pubtype = "Journal" AND cited.pubtype = "Journal"
 RETURN DISTINCT cite.uid

↓ cite.uidでloop

MATCH (cited:source)<-[r:reference]-(cite:source)
 WHERE cite.uid = "%s" AND cited.pubtype = "Journal"
 RETURN DISTINCT cite.uid, cite.title_source, cited.uid, cited.title_source, cited.pubyear'
```