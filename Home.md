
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
background-color:white;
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
#contactdiv1{
opacity:0.92;
position: absolute;
top: 0px;
left: 0px;
height: 15%;
width: 25%;

display: none;
}

#contactdiv{
opacity:0.92;
position: absolute;
top: 0px;
left: 0px;
height: 100%;
width: 100%;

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
#contact1{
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
#contact1{
left: 50%;
top: 50%;
margin-left:-210px;
margin-top:-255px;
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

.overlay {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.7);
  transition: opacity 500ms;
  visibility: hidden;
  opacity: 0;
}

.overlay:target {
  visibility: visible;
  opacity: 1;
}

.popup {
  margin: 70px auto;
  padding: 5% 2%;
  background: #fff;
  border-radius: 40px;
  border: 10px solid #ccc;
  width: 50%;
  border: 3px solid rgba(55, 174, 204, 0.9);
  position: relative;
  transition: all 5s ease-in-out;
}

.popup h2 {
  margin-top: 0;
  color: #666;
  font-size: 40px;
  text-align: center;
  font-family: Tahoma, Arial, sans-serif;
  padding-bottom: 10px;
  margin: 0;
}

.popup h1 {
  margin-top: 0;
  color: #333;
  font-size: 40px;
  text-align: center;
  font-family: Tahoma, Arial, sans-serif;
}

.form .close {
  position: absolute;
  top: 0px;
  right: 2%;
  transition: all 200ms;
  font-size: 80px;
  font-weight: bold;
  text-decoration: none;
  border-radius: 50px;
  color: #333;
}

.form .close:before {
  content: "×";
}

.form .close:hover {
  color: orange;
}
.myDIV {
    width: 100%;
    padding: 50px 0;
    text-align: center;
    background-color: lightblue;
    margin-top:20px;
}

#close {
    float:right;
    display:inline-block;
    padding:2px 5px;
    background:#ccc;
}

#close:hover {
        float:right;
        display:inline-block;
        padding:2px 5px;
        background:#ccc;
    color:#fff;
    }
	input.invalid, textarea.invalid{
	border: 2px solid red;
}

input.valid, textarea.valid{
	border: 2px solid green;
}
.error{
	display: none;
	margin-left: 10px;
}		

.error_show{
	color: red;
	margin-left: 10px;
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
alert("test");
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
	
	
	function doAjaxPost() {  
	
    if(doAjaxPost1())
	{
      var form=$('#superuserID');
      alert("1"+form);

    $.ajax({  
     type : "POST",   
     url : "AddUser.html",   
     data:form.serialize(),
	 
	 
     success : function(response) {  
     if(response=="Success")
	 {
	 display();
	 }
     },  
     error : function(e) {  
      alert('Error: ' + e);   
     }  
    });  
   }  
   }
   function display()
{
$("#contactdiv").css("display", "none");
$("#contactdiv1").css("display", "block");


$("#contact1 #cancel").click(function() {
$(this).parent().parent().hide();
});
}
$(document).ready(function() {
    $('#closeButton').on('click', function(e) { 
        $('#previewBox').remove(); 
    });
});

function doAjaxPost1(){
 
var message = $("textarea#message").val();
var re = /^[a-zA-Z0-9_]*$/;
var messagereg=re.test(message);

   if($.trim($('#message').val()) == ''){
      $("span#message_error1").show();
}
else if(!messagereg)
{
alert(messagereg);
$("span#message_error").show();
$("input#message").focus();
}
else
{

$("span#message_error").hide();
$("span#message_error1").hide();
return true;
}

/*$('#message').keyup(function(event) {
	var input=$(this);
	

	var re = /^[a-zA-Z0-9_]*$/;
	var message=re.test(input.val());
	alert(message);
	
	console.log(message);
	if(message){input.removeClass("invalid").addClass("valid");}
	else{input.removeClass("valid").addClass("invalid");}	

}*/
}
function validate()
{

var message = $("textarea#message").val();


if($.trim($('#message').val()) == ''){
      $("span#message_error1").show();
}else{
$("span#message_error1").hide();
return true;
}
doAjaxPost1();
}
</script>
  </head>
<body onLoad="buildHtmlTable('#excelDataTable')">

  <table id="excelDataTable" border="1">
 

  </table>
  

  
<div id="contactdiv1" class="form">
 <button id="closeButton">Close</button>
<h3>Thanking you email will be sent to admin</h3>
</div>

  
  <div id="contactdiv">
<form class="form"  id="superuserID" autocomplete="off">
<@spring.bind "user" />

<h3>Contact Form</h3>
<hr/><br/>

<label>FName: <span>*</span></label>
<br/>
<@spring.bind "user.fname" />
<input type="text" id="fname" name="fname" placeholder="fname"/><br/>
<br/>
<label>LName: <span>*</span></label>
<br/>
<@spring.bind "user.lname" />
<input type="text" id="lname" name="lname" placeholder="lname"/><br/>
<br/>
<label>Email: <span>*</span></label>
<br/>
<@spring.bind "user.email" />
<input type="text" id="email" name="email" placeholder="Email"/><br/>
<br/>

<label>Message:</label>
<br/>
<@spring.bind "user.message" />
<textarea id="message" name="message" required="true" placeholder="Message......."  onkeyup="doAjaxPost1();"></textarea><br/>
<br/>
<span class="error" id="message_error">Please Enter only alphanumeric values !</span>	
<span class="error" id="message_error1">Please enter the message it is not empty</span>	
<input type="button" id="send" value="Send" onclick="doAjaxPost();" />
<input type="button" id="cancel" value="Cancel"/>
<br/>
</form>

</div>

</body>
</html>