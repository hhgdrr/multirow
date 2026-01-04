# multirow
How to use \multirow correctly?
3

I want to make a table like this: enter image description here

With the following code:

\documentclass{article}
\usepackage[svgnames,table]{xcolor}

\usepackage{multirow}

\usepackage{booktabs}

\newcommand\heading[1]{\multicolumn1l{\textcolor{White}{\large\textbf{#1}\strut}}}

\usepackage{etoolbox}
\newcommand\colouredRows{}% initialise empty list
\forcsvlist{\listadd\colouredRows}{ 7, 8, 9, 10}
\newcommand\SetRowColour{%
  \xifinlist{\number\rownum}\colouredRows{\cellcolor{DodgerBlue!20}}{}%
}

\usepackage{array}
\newcolumntype{C}{>{\centering\arraybackslash}c}
\newcolumntype{L}{>{\raggedright\arrybackslash}l}
\newcolumntype{R}{>{\raggedleft\arraybackslash}r}

\rowcolors{2}{White}{white}% initialise the \rownum counter from xcolor
\begin{document}
\begin{center}
    \begin{tabular}{ LL CCCC R }
      \rowcolor{MidnightBlue}
      \heading{Student} 
      & \heading{Marker} 
      & \multicolumn{4}\heading{\textcolor{White}{\large\textbf{Essay}}}
      & \heading{Total} \\
                & & Originality & Synthesis & Effort & Overall & \\
                \cmidrule(lr){3-6}
                            \multirow{2}*{James} & Alice  & 9 & 8 & 7 & 8.0 & \multirow{4}*{\textbf{7.9}}\\
                              & Amelia & 8 & 9 & 7 & 8.0 & \\
                              & Anton  & 9 & 7 & 7 & 7.7 & \\
                              & Arthur & 7 & 8 & 8 & 7.7 & \\
                              & Alice  & 9 & 9 & 7 & 8.3 & \\
                              & Amelia & 9 & 8 & 8 & 8.3 & \\
                              & Anton  & 8 & 8 & 8 & 8.0 & \\
                              & Arthur & 7 & 9 & 7 & 7.7 & \\
                              & Alice  &10 & 9 &10 & 9.7 & \\
                              & Amelia & 9 & 7 & 8 & 8.0 & \\
                              & Anton  & 9 & 8 & 8 & 8.3 & \\
                              & Arthur & 9 &10 & 9 & 9.3 & \\
    \end{tabular}
\end{center}

\end{document}
But the \multirow command makes some problems. enter image description here

Any help would be appreciated.

tablesmultirowarrays
Share
Improve this question
Follow
edited Mar 5, 2021 at 8:29
asked Mar 5, 2021 at 6:37
WYW's user avatar
WYW
13722 silver badges1010 bronze badges
Please start by fixing obvious typos; e.g., by changing \aarrybackslash to \arraybackslash and \cntering to \centering. – 
Mico
 CommentedMar 5, 2021 at 6:59 
1
@Mico got it, thx – 
WYW
 CommentedMar 5, 2021 at 7:09
Add a comment
3 Answers
Sorted by:

Highest score (default)
4

Since the question is about how to use \multirow correctly, I've simplified the layout by omitting all directives related to color, font size, and font weight.

enter image description here

\documentclass{article}
\usepackage{multirow,booktabs}

\begin{document}
\begin{center}
\begin{tabular}{@{} ll cccc r @{}}
\toprule
  Student & Marker & \multicolumn{4}{c}{Essay} & Total \\
\cmidrule(lr){3-6}
  & & Originality & Synthesis & Effort & Overall & \\
\midrule
      \multirow{4}{*}{James}  & Alice  & 9 & 8 & 7 & 8.0 & \multirow{4}{*}{7.9}\\
                              & Amelia & 8 & 9 & 7 & 8.0 & \\
                              & Anton  & 9 & 7 & 7 & 7.7 & \\
                              & Arthur & 7 & 8 & 8 & 7.7 & \\ 
      \addlinespace
      \multirow{4}{*}{Janice} & Alice  & 9 & 9 & 7 & 8.3 & \multirow{4}{*}{8.1}\\
                              & Amelia & 9 & 8 & 8 & 8.3 & \\
                              & Anton  & 8 & 8 & 8 & 8.0 & \\
                              & Arthur & 7 & 9 & 7 & 7.7 & \\ 
      \addlinespace
      \multirow{4}{*}{Julie}  & Alice  &10 & 9 &10 & 9.7 & \multirow{4}{*}{8.8}\\
                              & Amelia & 9 & 7 & 8 & 8.0 & \\
                              & Anton  & 9 & 8 & 8 & 8.3 & \\
                              & Arthur & 9 &10 & 9 & 9.3 & \\
\bottomrule
\end{tabular}
\end{center}
\end{document}
Share
Improve this answer
Follow
answered Mar 5, 2021 at 7:49
Mico's user avatar
Mico
554k5757 gold badges757757 silver badges1.3k1.3k bronze badges
1
Thanks for answering. :) – 
WYW
 CommentedMar 5, 2021 at 8:30
Add a comment
3

enter image description here

Edit: multirow cells should be written after coloring table rows, so it should be placed to the last color cell with negative number of spanned rows. That table code has unified form, In MWE below all multirow cells are written on the same way.

In comparison to your code, the following changes are done:

redefined is \heading command
defined is command for multicolumn cells
for the first four columns with numbers are used S column type
for table is used tabularx (for evenly distributed columns with numbers, X column cells are employed in definition for \mcx command used for column headings in S columns)
corrected are definitions of new column types (as you defined them have no sense)
MWE below reproduce table as you show in image in question
\documentclass{article}
\usepackage[svgnames,table]{xcolor}
\usepackage{booktabs, multirow, tabularx}
\newcolumntype{C}{>{\centering\arraybackslash}X}
\newcolumntype{L}{>{\raggedright\arraybackslash}X}
%\newcolumntype{R}{>{\raggedleft\arraybackslash}X}
\usepackage{siunitx}

\NewExpandableDocumentCommand\heading{m}
    {\large\textbf{\textcolor{white}{#1}}}
\NewExpandableDocumentCommand\mcc{O{1}m}
    {\multicolumn{#1}{c}{#2}}
\NewExpandableDocumentCommand\mcx{O{1}m}
    {\multicolumn{#1}{C}{#2}}
    
\begin{document}
\begin{center}
\setlength\extrarowheight{2pt}
\setlength\tabcolsep{3pt}
    \begin{tabularx}{\linewidth}{ll *{3}{S[table-format=2.0]}
                                         S[table-format=1.1] c}
    \rowcolor{MidnightBlue}
\heading{Student}
    & \heading{Marker}
        & \mcc[4]{\heading{Essay}}
            & \heading{Total}           \\
    &   & \mcx{Originality} 
            & \mcx{Synthesis} 
                & \mcx{Effort} 
                    & \mcx{Overall} & \\
    \cmidrule(lr){3-6}
    & Alice  & 9 & 8 & 7 & 8.0 & \\
    & Amelia & 8 & 9 & 7 & 8.0 & \\
    & Anton  & 9 & 7 & 7 & 7.7 & \\
\multirow{-3.8}{*}{James}
    & Arthur & 7 & 8 & 8 & 7.7 & \multirow{-3.8}{*}{\textbf{7.9}} \\
    \rowcolor{cyan!20}
    & Alice  & 9 & 9 & 7 & 8.3 & \\
    \rowcolor{cyan!20}
    & Amelia & 9 & 8 & 8 & 8.3 & \\
    \rowcolor{cyan!20}
    & Anton  & 8 & 8 & 8 & 8.0 & \\
    \rowcolor{cyan!20}
\multirow{-3.8}{*}{Janice}
    & Arthur & 7 & 9 & 7 & 7.7 & \multirow{-3.8}{*}{\textbf{8.1}}\\
    & Alice  &10 & 9 &10 & 9.7 & \\
    & Amelia & 9 & 7 & 8 & 8.0 & \\
    & Anton  & 9 & 8 & 8 & 8.3 & \\
\multirow{-3.8}{*}{Julie}
    & Arthur & 9 &10 & 9 & 9.3 & \multirow{-3.8}{*}{\textbf{7.9}}\\
    \bottomrule
    \end{tabularx}
\end{center}

\end{document}
Share
Improve this answer
Follow
edited Mar 5, 2021 at 8:41
answered Mar 5, 2021 at 7:20
Zarko's user avatar
Zarko
318k2525 gold badges191191 silver badges400400 bronze badges
Hi Zarko, thanks for answering. Why you use -3.8 in multirow? After compilation, the page seems too long to view. – 
WYW
 CommentedMar 5, 2021 at 7:37
@WYW, see added explanation. -3.8 is selected after estimation that it better vertical center contents of multirow cells (as -4). Table is in comparison to your only wee bit wider and is a wee bit higher (for number of rows x \extrarowheight). 

https://vk.com/club229540809

https://vk.com/club229540803

https://vk.com/club229540796

https://vk.com/club229540791

https://vk.com/club229540785

https://vk.com/club229540781

https://vk.com/club229540779

https://vk.com/club229540777

https://vk.com/club229540770

https://vk.com/club229540764

https://vk.com/club229540759

https://vk.com/club229540756

https://vk.com/club229540734

https://vk.com/club229540697

https://vk.com/club229540730

https://vk.com/club229540726

https://vk.com/club229540716

https://vk.com/club229540709

https://vk.com/club229540703

https://vk.com/club229540689

https://vk.com/club229540685

https://vk.com/club229540679

https://vk.com/club229540671

https://vk.com/club229540650

https://vk.com/club229540643

https://vk.com/club229540639

https://vk.com/club229540631

https://vk.com/club229540616

https://vk.com/club229540611

https://vk.com/club229540607

https://vk.com/club229599894

https://vk.com/club229599884

https://vk.com/club229599905

https://vk.com/club229599923

https://vk.com/club229599942

https://vk.com/club229599930

https://vk.com/club229599880

https://vk.com/club229599871

https://vk.com/club229599836

https://vk.com/club229599831

https://vk.com/club229599843

https://vk.com/club229599848

https://vk.com/club229599861

https://vk.com/club229599856

https://vk.com/club229599951

https://vk.com/club229599957

https://vk.com/club229600109

https://vk.com/club229600105

https://vk.com/club229600114

https://vk.com/club229600123

https://vk.com/club229600138

https://vk.com/club229600133

https://vk.com/club229600096

https://vk.com/club229600091

https://vk.com/club229600054

https://vk.com/club229600046

https://vk.com/club229600077

https://vk.com/club229600085

https://vk.com/club229600087

https://vk.com/club229599823

https://vk.com/club229541038

https://vk.com/club229541028

https://vk.com/club229541026

https://vk.com/club229541020

https://vk.com/club229541014

https://vk.com/club229541009

https://vk.com/club229541002

https://vk.com/club229540997

https://vk.com/club229540990

https://vk.com/club229540979

https://vk.com/club229540973

https://vk.com/club229540966

https://vk.com/club229540960

https://vk.com/club229540947

https://vk.com/club229540943

https://vk.com/club229540934

https://vk.com/club229540926

https://vk.com/club229540919

https://vk.com/club229540913

https://vk.com/club229540908

https://vk.com/club229540903

https://vk.com/club229540895

https://vk.com/club229540891

https://vk.com/club229540888

https://vk.com/club229540880

https://vk.com/club229540839

https://vk.com/club229540871

https://vk.com/club229540868

https://vk.com/club229540860

https://vk.com/club229540855

https://vk.com/club229599949

https://vk.com/club229599945

https://vk.com/club229599956

https://vk.com/club229599965

https://vk.com/club229599981

https://vk.com/club229599977

https://vk.com/club229599934

https://vk.com/club229599932

https://vk.com/club229599887

https://vk.com/club229599874

https://vk.com/club229599906

https://vk.com/club229599914

https://vk.com/club229599926

https://vk.com/club229599920

https://vk.com/club229600001

https://vk.com/club229600007

https://vk.com/club229600058

https://vk.com/club229600056

https://vk.com/club229600061

https://vk.com/club229600066

https://vk.com/club229600074

https://vk.com/club229600071

https://vk.com/club229600048

https://vk.com/club229600044

https://vk.com/club229600016

https://vk.com/club229600011

https://vk.com/club229600028

https://vk.com/club229600036

https://vk.com/club229600041

https://vk.com/club229599859

https://vk.com/club229541219

https://vk.com/club229541211

https://vk.com/club229541207

https://vk.com/club229541204

https://vk.com/club229541198

https://vk.com/club229541194

https://vk.com/club229541188

https://vk.com/club229541185

https://vk.com/club229541178

https://vk.com/club229541174

https://vk.com/club229541167

https://vk.com/club229541162

https://vk.com/club229541156

https://vk.com/club229541153

https://vk.com/club229541146

https://vk.com/club229541136

https://vk.com/club229541129

https://vk.com/club229541123

https://vk.com/club229541117

https://vk.com/club229541110

https://vk.com/club229541105

https://vk.com/club229541100

https://vk.com/club229541094

https://vk.com/club229541088

https://vk.com/club229541084

https://vk.com/club229541080

https://vk.com/club229541075

https://vk.com/club229541069

https://vk.com/club229541066

https://vk.com/club229541054

https://vk.com/club229600372

https://vk.com/club229600367

https://vk.com/club229600383

https://vk.com/club229600394

https://vk.com/club229600411

https://vk.com/club229600397

https://vk.com/club229600360

https://vk.com/club229600353

https://vk.com/club229600317

https://vk.com/club229600309

https://vk.com/club229600328

https://vk.com/club229600335

https://vk.com/club229600348

https://vk.com/club229600344

https://vk.com/club229600428

https://vk.com/club229600434

https://vk.com/club229600496

https://vk.com/club229600491

https://vk.com/club229600497

https://vk.com/club229600499

https://vk.com/club229600505

https://vk.com/club229600502

https://vk.com/club229600489

https://vk.com/club229600484

https://vk.com/club229600451

https://vk.com/club229600445

https://vk.com/club229600455

https://vk.com/club229600457

https://vk.com/club229600472

https://vk.com/club229600303

https://vk.com/club229541495

https://vk.com/club229541491

https://vk.com/club229541481

https://vk.com/club229541433

https://vk.com/club229541430

https://vk.com/club229541427

https://vk.com/club229541413

https://vk.com/club229541403

https://vk.com/club229541397

https://vk.com/club229541395

https://vk.com/club229541389

https://vk.com/club229541384

https://vk.com/club229541382

https://vk.com/club229541379

https://vk.com/club229541375

https://vk.com/club229541370

https://vk.com/club229541365

https://vk.com/club229541361

https://vk.com/club229541357

https://vk.com/club229541351

https://vk.com/club229541346

https://vk.com/club229541293

https://vk.com/club229541287

https://vk.com/club229541271

https://vk.com/club229541260

https://vk.com/club229541255

https://vk.com/club229541251

https://vk.com/club229541247

https://vk.com/club229541240

https://vk.com/club229541231

https://vk.com/club229600292

https://vk.com/club229600282

https://vk.com/club229600295

https://vk.com/club229600300

https://vk.com/club229600304

https://vk.com/club229600272

https://vk.com/club229600266

https://vk.com/club229600313

https://vk.com/club229600320

https://vk.com/club229600379

https://vk.com/club229600390

https://vk.com/club229600395

https://vk.com/club229600400

https://vk.com/club229600370

https://vk.com/club229600365

https://vk.com/club229600329

https://vk.com/club229600343

https://vk.com/club229600349

https://vk.com/club229600355

https://vk.com/club229541636

https://vk.com/club229541683

https://vk.com/club229541680

https://vk.com/club229541672

https://vk.com/club229541668

https://vk.com/club229541662

https://vk.com/club229541655

https://vk.com/club229541646

https://vk.com/club229541642

https://vk.com/club229541640

https://vk.com/club229541632

https://vk.com/club229541624

https://vk.com/club229541620

https://vk.com/club229541614

https://vk.com/club229541607

https://vk.com/club229541603

https://vk.com/club229541596

https://vk.com/club229541593

https://vk.com/club229541589

https://vk.com/club229541585

https://vk.com/club229541580

https://vk.com/club229541575

https://vk.com/club229541570

https://vk.com/club229541561

https://vk.com/club229541556

https://vk.com/club229541551

https://vk.com/club229541548

https://vk.com/club229541539

https://vk.com/club229541529

https://vk.com/club229541519

https://vk.com/club229541958

https://vk.com/club229541954

https://vk.com/club229541946

https://vk.com/club229541939

https://vk.com/club229541935

https://vk.com/club229541926

https://vk.com/club229541919

https://vk.com/club229541911

https://vk.com/club229541904

https://vk.com/club229541899

https://vk.com/club229541894

https://vk.com/club229541885

https://vk.com/club229541882

https://vk.com/club229541872

https://vk.com/club229541863

https://vk.com/club229541856

https://vk.com/club229541850

https://vk.com/club229541844

https://vk.com/club229541840

https://vk.com/club229541804

https://vk.com/club229541800

https://vk.com/club229541796

https://vk.com/club229541793

https://vk.com/club229541784

https://vk.com/club229541779

https://vk.com/club229541771

https://vk.com/club229541764

https://vk.com/club229541757

https://vk.com/club229541750

https://vk.com/club229541746

https://vk.com/club229542190

https://vk.com/club229542186

https://vk.com/club229542182

https://vk.com/club229542179

https://vk.com/club229542176

https://vk.com/club229542175

https://vk.com/club229542165

https://vk.com/club229542163

https://vk.com/club229542138

https://vk.com/club229542133

https://vk.com/club229542130

https://vk.com/club229542127

https://vk.com/club229542122

https://vk.com/club229542117

https://vk.com/club229542111

https://vk.com/club229542103

https://vk.com/club229542099

https://vk.com/club229542097

https://vk.com/club229542094

https://vk.com/club229542085

https://vk.com/club229542082

https://vk.com/club229542076

https://vk.com/club229542071

https://vk.com/club229542067

https://vk.com/club229542059

https://vk.com/club229542051

https://vk.com/club229542045

https://vk.com/club229542040

https://vk.com/club229542035

https://vk.com/club229542026

https://vk.com/club229542451

https://vk.com/club229542447

https://vk.com/club229542441

https://vk.com/club229542437

https://vk.com/club229542435

https://vk.com/club229542433

https://vk.com/club229542432

https://vk.com/club229542428

https://vk.com/club229542423

https://vk.com/club229542419

https://vk.com/club229542414

https://vk.com/club229542411

https://vk.com/club229542409

https://vk.com/club229542406

https://vk.com/club229542384

https://vk.com/club229542377

https://vk.com/club229542375

https://vk.com/club229542373

https://vk.com/club229542371

https://vk.com/club229542366

https://vk.com/club229542360

https://vk.com/club229542359

https://vk.com/club229542353

https://vk.com/club229542351

https://vk.com/club229542349

https://vk.com/club229542348

https://vk.com/club229542346

https://vk.com/club229542344

https://vk.com/club229542341

https://vk.com/club229542335

https://vk.com/club229541698

https://vk.com/club229541689

https://vk.com/club229541684

https://vk.com/club229541681

https://vk.com/club229541674

https://vk.com/club229541670

https://vk.com/club229541667

https://vk.com/club229541657

https://vk.com/club229541651

https://vk.com/club229541644

https://vk.com/club229541641

https://vk.com/club229541639

https://vk.com/club229541634

https://vk.com/club229541630

https://vk.com/club229541625

https://vk.com/club229541617

https://vk.com/club229541613

https://vk.com/club229541608

https://vk.com/club229541605

https://vk.com/club229541597

https://vk.com/club229541594

https://vk.com/club229541590

https://vk.com/club229541572

https://vk.com/club229541565

https://vk.com/club229541562

https://vk.com/club229541557

https://vk.com/club229541552

https://vk.com/club229541545

https://vk.com/club229541540

https://vk.com/club229541532

https://vk.com/club229541986

https://vk.com/club229541977

https://vk.com/club229541972

https://vk.com/club229541959

https://vk.com/club229541953

https://vk.com/club229541944

https://vk.com/club229541941

https://vk.com/club229541936

https://vk.com/club229541928

https://vk.com/club229541921

https://vk.com/club229541917

https://vk.com/club229541906

https://vk.com/club229541900

https://vk.com/club229541896

https://vk.com/club229541887

https://vk.com/club229541883

https://vk.com/club229541875

https://vk.com/club229541867

https://vk.com/club229541860

https://vk.com/club229541808

https://vk.com/club229541805

https://vk.com/club229541801

https://vk.com/club229541798

https://vk.com/club229541791

https://vk.com/club229541786

https://vk.com/club229541780

https://vk.com/club229541773

https://vk.com/club229541766

https://vk.com/club229541760

https://vk.com/club229541753

https://vk.com/club229542162

https://vk.com/club229542160

https://vk.com/club229542157

https://vk.com/club229542151

https://vk.com/club229542145

https://vk.com/club229542142

https://vk.com/club229542141

https://vk.com/club229542135

https://vk.com/club229542131

https://vk.com/club229542128

https://vk.com/club229542124

https://vk.com/club229542118

https://vk.com/club229542112

https://vk.com/club229542105

https://vk.com/club229542102

https://vk.com/club229542098

https://vk.com/club229542095

https://vk.com/club229542089

https://vk.com/club229542084

https://vk.com/club229542077

https://vk.com/club229542073

https://vk.com/club229542069

https://vk.com/club229542065

https://vk.com/club229542053

https://vk.com/club229542047

https://vk.com/club229542041

https://vk.com/club227026154

https://vk.com/club229542037

https://vk.com/club229542029

https://vk.com/club229542022

https://vk.com/club229542019

https://vk.com/club229492803

https://vk.com/club229492796

https://vk.com/club229492790

https://vk.com/club229492782

https://vk.com/club229492780

https://vk.com/club229492774

https://vk.com/club229492772

https://vk.com/club229492768

https://vk.com/club229492766

https://vk.com/club229492761

https://vk.com/club229492755

https://vk.com/club229492751

https://vk.com/club229492595

https://vk.com/club229492745

https://vk.com/club229492738

https://vk.com/club229492734

https://vk.com/club229492583

https://vk.com/club229492581

https://vk.com/club229492574

https://vk.com/club229492563

https://vk.com/club229492547

https://vk.com/club229492565

https://vk.com/club229492542

https://vk.com/club229492521

https://vk.com/club229492420

https://vk.com/club229492383

https://vk.com/club229492431

https://vk.com/club229492485

https://vk.com/club229492515

https://vk.com/club229492506

https://vk.com/club229542345

https://vk.com/club229542342

https://vk.com/club229542336

https://vk.com/club229542332

https://vk.com/club229542327

https://vk.com/club229542323

https://vk.com/club229542320

https://vk.com/club229542312

https://vk.com/club229542286

https://vk.com/club229542281

https://vk.com/club229542276

https://vk.com/club229542271

https://vk.com/club229542266

https://vk.com/club229542262

https://vk.com/club229542258

https://vk.com/club229542251

https://vk.com/club229542248

https://vk.com/club229542242

https://vk.com/club229490875

https://vk.com/club229542237

https://vk.com/club229542233

https://vk.com/club229542229

https://vk.com/club229542225

https://vk.com/club229542221

https://vk.com/club229542217

https://vk.com/club229542215

https://vk.com/club229542212

https://vk.com/club229542205

https://vk.com/club229542201

https://vk.com/club229542199

https://vk.com/club229542195

https://vk.com/club229490881

https://vk.com/club229490863

https://vk.com/club229490749

https://vk.com/club229490828

https://vk.com/club229490818

https://vk.com/club229490794

https://vk.com/club229490778

https://vk.com/club229490766

https://vk.com/club229490758

https://vk.com/club229490734

https://vk.com/club229490727

https://vk.com/club229490718

https://vk.com/club229490713

https://vk.com/club229490707

https://vk.com/club229490692

https://vk.com/club229490634

https://vk.com/club229490620

https://vk.com/club229490644

https://vk.com/club229490651

https://vk.com/club229490665

https://vk.com/club229490683

https://vk.com/club229490675

https://vk.com/club229490592

https://vk.com/club229490434

https://vk.com/club229490415

https://vk.com/club229490545

https://vk.com/club229490546

https://vk.com/club229490580

https://vk.com/club229490382

https://ldsvc.livejournal.com/

https://mnkqh.livejournal.com/

https://zwfpl.livejournal.com/

https://grvwy.livejournal.com/

https://eobwn.livejournal.com/

https://mqzfk.livejournal.com/

https://gqgwm.livejournal.com/

https://gjisj.livejournal.com/

https://nwvdh.livejournal.com/

https://goeyi.livejournal.com/

https://cuwni.livejournal.com/

https://bipak.livejournal.com/

https://xreio.livejournal.com/

https://gzqzk.livejournal.com/

https://oywxq.livejournal.com/

https://twovh.livejournal.com/

https://qgvhb.livejournal.com/

https://qicxz.livejournal.com/

https://ygtys.livejournal.com/

https://ecgmx.livejournal.com/

https://ksxnv.livejournal.com/

https://joarq.livejournal.com/

https://klaab.livejournal.com/

https://nwbhs.livejournal.com/

https://zmkbo.livejournal.com/

https://bsssm.livejournal.com/

https://tqkam.livejournal.com/

https://fqgbe.livejournal.com/

https://wtkqc.livejournal.com/

https://hntuo.livejournal.com/

https://mqtfc.livejournal.com/

https://bkyqu.livejournal.com/

https://omatv.livejournal.com/

https://jzryc.livejournal.com/

https://iwwbk.livejournal.com/

https://brbgh.livejournal.com/

https://leewd.livejournal.com/

https://zxsnw.livejournal.com/

https://vpwhr.livejournal.com/

https://lgffi.livejournal.com/

https://hpfaj.livejournal.com/

https://obfcy.livejournal.com/

https://lodmm.livejournal.com/

https://hvmkh.livejournal.com/

https://qbarc.livejournal.com/

https://cvkpt.livejournal.com/

https://haaea.livejournal.com/

https://rztao.livejournal.com/

https://kodeo.livejournal.com/

https://cnwsq.livejournal.com/

https://zidyi.livejournal.com/

https://tlaeb.livejournal.com/

https://lveup.livejournal.com/

https://stdnj.livejournal.com/

https://kmpsz.livejournal.com/

https://jmyge.livejournal.com/

https://mkbbe.livejournal.com/

https://qsdlv.livejournal.com/

https://fooee.wordpress.com

https://fffgee.wordpress.com

https://dfege.wordpress.com

https://eeehhe.wordpress.com

https://fnchs.wordpress.com/

https://chnnl4.wordpress.com/

https://llumt.wordpress.com/

https://vvaspe.wordpress.com/

https://uquua.wordpress.com/

https://emyiq.wordpress.com/

https://xvbmg.wordpress.com/

https://ocmkq.wordpress.com/

https://ggnnn.wordpress.com/

https://devqd.wordpress.com/

https://ihegw.wordpress.com/

https://xwezx.wordpress.com/

https://ofxhb.wordpress.com/

https://fooee.wordpress.com/

https://fffgee.wordpress.com/

https://dfege.wordpress.com/
