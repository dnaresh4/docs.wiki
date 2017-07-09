
<html>
<#import "spring.ftl" as spring />
<@spring.bind "model" />
  <style>
  table {
  position: relative;
  width: 650px;
  background-color: #aaa;
  overflow: hidden;
  border-collapse: collapse;
}

/*thead*/
thead {
  position: relative;
  display: block; /*seperates the header from the body allowing it to be positioned*/
  width: 650px;
  overflow: visible;
}

thead th {
  background-color: #99a;
  min-width: 130px;
  height: 32px;
  border: 1px solid #222;
}



/*tbody*/
tbody {
  position: relative;
  display: block; /*seperates the tbody from the header*/
  width: 650px;
  height: 239px;
  overflow: scroll;
}

tbody td {
  background-color: #bbc;
  min-width: 130px;
  border: 1px solid #222;
  text-align:center;
}




#onclick{
padding:3px;
color:green;
cursor:pointer;
padding:5px 5px 5px 15px;
width:70px;
color:white;
background-color:#123456;
box-shadow:1px 1px 5px grey;
border-radius:3px;
}
b{
font-size:18px;
text-shadow:1px 0px 3px gray;
}
#popup{
padding-top:80px;
}
.form{
border-radius:2px;
padding:20px 30px;
box-shadow:0 0 15px;
font-size:14px;
font-weight:bold;
width:350px;
margin:20px 250px 0 35px;
float:left;
}
input{
width:100%;
height:35px;
margin-top:5px;
border:1px solid #999;
border-radius:3px;
padding:5px;
}
input[type=button]{
background-color:#123456;
border:1px solid white;
font-family: 'Fauna One', serif;
font-Weight:bold;
font-size:18px;
color:white;
width:49%;
}
textarea{
width:100%;
height:80px;
margin-top:5px;
border-radius:3px;
padding:5px;
resize:none;
}
#contactdiv{
opacity:0.92;
position: absolute;
top: 0px;
left: 0px;
height: 100%;
width: 100%;
background: #000;
display: none;
}

#login,#contact{
width:350px;
margin:0px;
background-color:white;
font-family: 'Fauna One', serif;
position: relative;
border: 5px solid rgb(90, 158, 181);
}
.img{
float: right;
margin-top: -35px;
margin-right: -37px;
}
#contact{
left: 50%;
top: 50%;
margin-left:-210px;
margin-top:-255px;
}
#login{
left: 50%;
top: 50%;
margin-left:-210px;
margin-top:-158px;
}
    </style>

<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>

<script>
function buildHtmlTable(selector) {

var myList =JSON.parse('${model.json}'); 
  var columns = addAllColumnHeaders(myList, selector);

  for (var i = 0; i < myList.length; i++) {
    var row$ = $('<tr/>');
    for (var colIndex = 0; colIndex < columns.length; colIndex++) {
	
      var cellValue = myList[i][columns[colIndex]];
	  if(colIndex==0){
                cellValue= "<a  href='#' onclick='testing();'>" +myList[i][columns[colIndex]]+"</a>";
				}
				
			if(colIndex==4)
             {
		     var appacess=myList[i][columns[colIndex]];
              var app="";
              var bullets="&#9830";
               for(var k=0;k<appacess.length;k++)
               {
               app+=bullets+""+appacess[k]+""+"<br>";
                
                }
                cellValue=app;
				}	
				
      if (cellValue == null) cellValue = "";
      row$.append($('<td/>').html(cellValue));
    }
    $(selector).append(row$);
  }
}

// Adds a header row to the table and returns the set of columns.
// Need to do union of keys from all records as some records may not contain
// all records.
function addAllColumnHeaders(myList, selector) {
  var columnSet = [];
  var headerTr$ = $('<tr/>');
  var tableThead$ = $('<thead/>');

  for (var i = 0; i < myList.length; i++) {
    var rowHash = myList[i];
    for (var key in rowHash) {
      if ($.inArray(key, columnSet) == -1) {
        columnSet.push(key);
		
        headerTr$.append($('<th/>').html(key));
		
      }
    }
  }
  tableThead$.append(headerTr$);
 $(selector).append(tableThead$);

  return columnSet;
}
 </script>
	
	<script>
	
	$(document).ready(function() {
  $('tbody').scroll(function(e) { //detect a scroll event on the tbody
  	/*
    Setting the thead left value to the negative valule of tbody.scrollLeft will make it track the movement
    of the tbody element. Setting an elements left value to that of the tbody.scrollLeft left makes it maintain 			it's relative position at the left of the table.    
    */
    $('thead').css("left", -$("tbody").scrollLeft()); //fix the thead relative to the body scrolling
    $('thead th:nth-child(1)').css("left", $("tbody").scrollLeft()); //fix the first cell of the header
    $('tbody td:nth-child(1)').css("left", $("tbody").scrollLeft()); //fix the first column of tdbody
  });
});

</script>
<script>
function testing()
{
$("#contactdiv").css("display", "block");

var tb1=document.getElementById("excelDataTable");
if(tb1!=null)
{
alert("1");
for(var i=0;i<tb1.rows.length;i++)
{
for(var j=0;i<tb1.rows[i].cells.length;i++)
tb1.rows[i].onclick=function(){ getval(this);};
}
}



$("#contact #cancel").click(function() {
$(this).parent().parent().hide();
});
}
	function getval(row)
	{
	alert("2");
	document.getElementById("fname").value=$(row).find('td:eq(0)').text();
	document.getElementById("lname").value=$(row).find('td:eq(1)').text();
	document.getElementById("email").value=$(row).find('td:eq(2)').text();
	document.getElementById("message").value=null;
	}
	
	function popupscreen()
	{
	// Contact form popup send-button click event.
$("#send").click(function() {


var message = $("#message").val();
if (message == ""){
alert("Please Fill All Fields");
}else{
if (validateEmail(email)) {
$("#").css("display", "none");
}else {
alert('Invalid Email Address');
}
function validateEmail(email) {
var filter = /^[\w\-\.\+]+\@[a-zA-Z0-9\.\-]+\.[a-zA-z0-9]{2,4}$/;
if (filter.test(email)) {
return true;
}else {
return false;
}
}
}
});
	}
	</script>
  </head>
<body onLoad="buildHtmlTable('#excelDataTable')">

  <table id="excelDataTable" border="1">
 

  </table>
  <a id="onclick" >Popup</a>
  <div id="contactdiv">
<form class="form" action="#" id="contact">
<img src="images/button_cancel.png" class="img" id="cancel"/>
<h3>Contact Form</h3>
<hr/><br/>
<label>FName: <span>*</span></label>
<br/>
<input type="text" id="fname" placeholder="fname"/><br/>
<br/>
<label>LName: <span>*</span></label>
<br/>
<input type="text" id="lname" placeholder="lname"/><br/>
<br/>
<label>Email: <span>*</span></label>
<br/>
<input type="text" id="email" placeholder="Email"/><br/>
<br/>

<label>Message:</label>
<br/>
<textarea id="message" placeholder="Message......."></textarea><br/>
<br/>
<input type="button" id="send" value="Send" onclick="popupscreen();"/>
<input type="button" id="cancel" value="Cancel"/>
<br/>
</form>
</div>
</div>
</body>
</html>