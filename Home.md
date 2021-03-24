  <div >
            <h1 class = "titre">General mixed-integer quadratically constrained problem instances</h1>
</div>

<blockquote> 
    <hr width="100%">
 <div >
      <p><a href="#Description"> Problem Description</a> </p>
      <p><a href="#Format">Files format</a> </p> 
  <p><a href="#solution"> Solutions of the instances</a> </p>
  <p><a href="#References">A few references where these instances are used</a> </p>
 
</div>


 <div >
    <p><br>
      <a name="Description"></a> <b>Problem description </b> &nbsp; </p>
    
  </div>


  <p> This library contains instances of quadratically constrained Mixed Integer Quadratic Programs (MIQCP_m) that can be formulated as follows:
<div>
<table>
           <tr> <td>  </td><td>  </td><td> Min </td> <td> f(x) = x<sup>t</sup> Q<sub>0 </sub> x + c<sup>t</sup> x</td> </tr>
                <tr> 
                 <td> (MIQCP<sub>m</sub>) </td> <td>  </td><td>s.t. </td> <td> 
		        <table>
                        <tr> <td> x<sup>t</sup> Q<sub>r </sub> x +c <sub>r </sub><sup>t</sup> x = bq<sub>r</sub> </td> <td>  </td> <td>  <i> r=1, ..., mq : mq quadratic equalities </i></td> </tr>
                       	<tr> <td> x<sup>t</sup> Q<sub>r </sub> x +c <sub>r </sub><sup>t</sup> x &le; bq<sub>r</sub> </td> <td>  </td> <td> <i> r=mq+1, ..., (mq+pq) : pq quadratic inequalities </i></td> </tr>
                       <tr> <td> 0 &le; l &le; x &le; u </td> <td> </td> <td> <i> n positive and lower and upper bounded variables </i> </td> </tr>
                        <tr> <td> x<sub>i</sub> &isin; N </td> <td></td> <td> <i> i=1,..,nb_int integer variables </i></td> </tr>
			<tr> <td> x<sub>i</sub> &isin; R </td> <td></td> <td> <i> i=nb_int,...,n real variables </i></td> </tr>
			</table> 
                </td>		                    
	      </tr>
</table>
</div>
<p > Where Q<sub>r</sub> &isin; S<sub>n</sub>, c<sub>r</sub> &isin; R<sup>n</sup>, bq &isin; R<sup>mq+pq</sup>, l &isin; R<sup>n</sup>, and u &isin; R<sup>n</sup>. In these instances, for all r= 0, ..., mq+pq, the submatrix of pure real quadratic
terms of each matrix Q<sub>r</sub> defined by (q<sub>(rij) &isin; {nb_int..n}x{nb_int..n}</sub> is positive semidefinite.</p>
</div>


<hr width="100%">

<div >
    <p>
     <a name="Format"></a> <b>Files format</b> &nbsp; </p>
    
  </div>

  <div >  <p> Each <b>.dat</b> file contains one instance, in the format of solver SMIQCP: <br/></p> </div>
<blockquote> 
<b>           
n nb_int 0 0 mq pq<br/>
u<br/>
u<sub>1</sub>, u<sub>2</sub>... u<sub>n</sub><br/>
l<br/>
l<sub>1</sub>, l<sub>2</sub>... l<sub>n</sub><br/>
Q<br/>
nnzQ<sub>0</sub><br/>
i j q<sub>0ij</sub><br/>
C<br/>
nnzc<sub>0</sub><br/>
i c<sub>0i</sub><br/>
Aq<br/>
nnzQ<sub>r</sub> + nnzc<sub>r</sub> r=1..mq<br/>
r 0 i+1 c<sub>ri</sub><br/>
r i+1 j+1 q<sub>rij</sub><br/>
bq<br/>
nnzb<sub>r</sub> r=1..mq<br/>
r i b<sub>ri</sub><br/>
Dq<br/>
nnzQ<sub>r</sub> + nnzc<sub>r</sub> r=1,..,pq <br/>
r 0 i+1 c<sub>ri</sub> <br/>
r i+1 j+1 q<sub>rij</sub><br/>
eq<br/>
nnze<sub>r</sub> r=1..pq<br/>
r i e<sub>ri</sub><br/>
</b>
</blockquote> 
</h4>

where <b> nnzM </b> is the number of non zero elements of matrix/vector <b>M</b>.   


<p> An example is available  <a
  href="example_iqcp_miqcp.html"> here </a> &nbsp; </b> </p>
  
<hr width="100%">
      <p><a name="solution"></a> <b>Solutions of the instances </b></p>

   <p>The optimal solution values are reported here :

 <li> <ul> <a  href="solutions_IQCP_1.html"> class IQCP<sub>1</sub> </a> &nbsp; </b> </p> </ul> </li>
<li> <ul> <a  href="solutions_IQCP_5.html"> class IQCP<sub>5</sub> </a> &nbsp; </b> </p> </ul> </li>
<li> <ul> <a  href="solutions_IQCP_0.html"> class IQCP<sub>0</sub> </a> &nbsp; </b> </p> </ul> </li> 
<li> <ul> <a  href="solutions_MIQCP_1.html"> class MIQCP<sub>1</sub> </a> &nbsp; </b> </p> </ul> </li>
 


<hr width="100%">
  <p><a name="References"></a> <b>A few references where these instances are used </b></p>

<p> [1] S. Elloumi and A. Lambert. <i> Global solution of non-convex quadratic=ally constrained quadratic programs </i> Optimization Methods and Software 34 (1): 98-114, (2019) <a href="https://doi.org/10.1080/10556788.2017.1350675" > DOI: 10.1080/10556788.2017.1350675 </A>
  </p>
<p> [2] A. Billionnet, S. Elloumi and A. Lambert. <i> Exact quadratic convex reformulations of mixed-integer quadratically constrained problems </i> Mathematical Programming serie A. 158 (1), 235-266 (2016) <a href="https://doi.org/10.1007/s10107-015-0921-2" > DOI: 10.1007/s10107-015-0921-2 </a>
</p>
  
<p> [3] A. Billionnet, S. Elloumi and A. Lambert. <i>Convex reformulations of
Integer Quadratically Constrained Problems</i>, ISMP (21th International Symposium
of Mathematical programming), Berlin, Germany, august 19-24, 2012.  </p>
<p> <p>[4] A. Billionnet, S. Elloumi and A. Lambert. <i> A solution method for quadratically constrained integer problems.</i> Optimization 2011, Lisbon, july, 2011. </p>
 
 