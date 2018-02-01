<!DOCTYPE html>
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
  <style>


    .menu_login_container table tr td {
    padding: 0 0 0 14px;
}

.loggedout_menubar {
    margin: 0 auto;
    padding-top: 13px;
    width: 980px;
}

.logon-btn{
    border-color: red;
    border-radius: 6px;
    padding: 0px 25px 0px 25px;
    background: #fff;
}

.html7magic{
    color: #8190a5;
    font-size:12px;
    margin-bottom: 2px;
}

.no-padding {
    padding-right: 0 !important;
    padding-left: 0 !important;
}
.no-padding-right {
    padding-right: 0 !important;
}
.inputmargin {
    margin-top: 10px !important;
}
  </style>
</head>
<body>

<nav class="navbar navbar-inverse" style="background: #fff; border-color:#fff">
    <div class="container-fluid">
        <div class="">
            <div class="collapse navbar-collapse menu_login_container" id="myNavbar">
                <ul class="nav navbar-nav">
                    <li ><a href="#">Home</a></li>
                </ul>
                <ul class="nav navbar-nav navbar-right">
                    <table cellspacing="0" role="presentation">
                        <tbody>
                        <tr>
                            <td><label class="html7magic" for="email">Email or Phone</label></td>
                            <td><label class="html7magic" for="pass">Password</label></td>
                        </tr>
                        <tr>
                            <td>
                                <input type="email" class="form-control" name="email" id="email" tabindex="1" data-testid="royal_email" style="height: 25px;">
                            </td>
                            <td>
                                <input type="password" class="form-control" name="pass" id="pass" tabindex="2" data-testid="royal_pass" style="height: 25px;">
                            </td>
                            <td>
                                <label id="loginbutton" for="u_0_y"><input class="logon-btn" value="Log In" tabindex="4" data-testid="royal_login_button" type="submit" id="u_0_y"></label>
                            </td>
                        </tr>
                        <tr>
                            <td class="login_form_label_field"></td>
                            <td class="login_form_label_field">
                                <div class="html7magic"><a href="https://www.facebook.com/recover/initiate?lwv=110">Forgot account?</a></div>
                            </td></tr>
                        </tbody>
                    </table>
                </ul>
            </div>
        </div>
    </div>
</nav>

<div class="container-fluid">
    <div class="row content" style="background:#f4f5f4;">
        <div class="col-sm-7 text-center" >
            <h1 style="padding-top: 5%;">Marketing Message</h1>
            <h3 style="padding-top: 2%;">The smartest way to get a job</h3>

            <p style="padding-top: 8%;">To be replaced by easy, simple illustration.</p>

        </div>
        <div class="col-sm-5" style="background:#fff;">
            <h1 style="padding-top: 5%;">Create an Account</h1>
            <form>
              <div class="form-group">
                  <div class="col-sm-6 no-padding" >
                    <input type="text" class="form-control" placeholder="First Name">
                  </div>
                  <div class="col-sm-6 no-padding" >
                    <input type="text" class="form-control" placeholder="Last Name">
                  </div>
              </div>
                <div class="col-sm-12 no-padding inputmargin" >
                    <input type="text" class="form-control"  placeholder="Email">
                </div>


                <div class="col-sm-12 no-padding inputmargin" >
                    <input type="text" class="form-control"  placeholder="Password">
                </div>
                <div class="col-sm-12 no-padding inputmargin" >
                <p >To be replaced by easy, simple illustration.</p>
                </div>
                <button type="button" class="btn btn-success inputmargin" style="margin-bottom:10%">Create Account</button>


              </div>

            </form>
        </div>
    </div>
</div>
</body>

<footer class="container-fluid text-center">
    <p>Footer Text</p>
</footer>

</html>
