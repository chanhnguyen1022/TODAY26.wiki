<%@ taglib uri="/WEB-INF/struts-bean.tld" prefix="bean"%>
<%@ taglib uri="/WEB-INF/struts-html.tld" prefix="html"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<html:html locale="true">
<head>
<title><bean:message key="welcome.title" /></title>

</head>
<html:base />
<body bgcolor="#2EFEF7">
<div>
	<table >
		<tr>
			<td ><h1 style="color: red;">Training</h1></td>
		</tr>
	</table>
	</div>
	<hr>
	<h2><p>Login</p></h2>
	<td><html:form action="/userlogin" method="post" >
			<table cellpadding="15" width="10%" class="signup" style="margin-left:40%;margin-top:5%;">
				<tr>
					<td align="center" colspan="2"><font size="5" color="#000080;"><h2>LOGIN</h2></font><br>
					<font color="red"><html:errors /></td>
				</tr>

				<tr align="center">
					<td><b>User Id:</b></td>
					<td width="10%"><html:text property="userid" size="30"
							maxlength="30"/></td>
				</tr>
				<tr align="center">
					<td><b>Password:</b></td>
					<td><html:password property="password" size="30"
							maxlength="30"/></td>
				</tr>

				<tr>
					<td align="center"><html:submit>Login</html:submit></td>
					<td align="center" id="reset"><html:reset>Clear</html:reset></td>
				</tr>

			</table>
		</html:form></td>
<script type="text/javascript">
	<!--
		// Form validation code will come here.
		function validate() {

			if (document.MyForm.userId.value === ""
					|| document.MyForm.userId.value === null) {
				document.getElementById("error").innerHTML = "ユーザーIDを入力してください。";

				return false;
			}
			if (document.MyForm.password.value === ""
					|| document.MyForm.password.value === null) {
				document.getElementById("error").innerHTML = "パスワードを入力してください。";

				return false;
			}
			return (true);
			}
		$("#reset").click(function(event) {
			document.MyForm.userId.value = "";
			document.MyForm.password.value = "";
			document.getElementById("error").innerHTML = "";
	
		});
		$("#formDemo").submit(function(event){
			return validate();
		});
	</script>
	
	</tr>
	</table>
</div>
		<hr  style="margin-top: 15%;">
		<div id="footer">
			<label>Copy right@ 2000-2008 FUJINET, All Rights Reserved.</label>

		</div>
<body>
</html:html>