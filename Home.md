The following sas codes can help you generate word cloud plot of a pdf file. 

* Download pdf file from web site to SAS work library;
filename outpdf "%sysfunc(getoption(work))/paper.pdf";
proc http method="get" 
   url="http://www.pdf-express.org/Conf/38837xp/versions/790375/PID4520099.pdf" 
   out=outpdf;
run;quit;

* Call pdftotxt.exe to convert pdf to text;
data _null_;
   exe = '"C:\Program Files\xpdfbin-win-3.04\bin32\pdftotext.exe"';
   dest = quote(cats(pathname("work"), '\paper.pdf'));
   command = trim(exe)||" "||dest;
   put command;
   call system(command);
run;

* Import text file into sas dataset;
* NOTE: You should have SAS Document Converte purchased;
proc tgfilter out=paper(where=(text ne ''))
   tgservice=(hostname="scnbix.apac.sas.com" port=54321)  
   srcdir="%sysfunc(getoption(work))"
   destdir="D:\sbjgay\tgfilter\ialp2016\txt"
   language="english"
   numchars=32000
   extlist="txt"
   force;
run;quit;

* Or you may import text file into sas dataset in this way;
data paper;
   infile "%sysfunc(getoption(work))\paper.txt" lrecl=32000 end=eof;
   length text $ 32000;
   retain text;
   input;
   text = trim(text) ||' '||trim(_infile_);
   if eof then output;
run;

* Add document id for each document;
data paper;
   set paper;
   document_id = _n_;
run;

* Parse document;
proc hptmine data=paper;
   doc_id document_id; var text;
   parse  notagging nonoungroups termwgt=none cellwgt=none
   stop=sashelp.engstop
   outparent=parent
   outterms=key
   reducef=0;
run;quit;

* Get stem freq data;
proc sql noprint;
   create table stem_freq as
   select distinct b.term as word, a._count_ as freq
   from parent as a
   left join key as b
   on a._TERMNUM_=b.key
   order by _count_ descending;
quit;

* Generate word cloud plot using R;
proc iml;
call ExportDataSetToR("stem_freq", "d" );

submit / R;
library(wordcloud)

# sort by frequency
d <- d[order(d$freq, decreasing = T), ]

# print wordcloud:
svg(filename="d://temp//wordcloud.svg", width=5, height=4)
wordcloud(d$word, d$freq)
dev.off()

endsubmit;
run;quit;

