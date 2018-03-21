<!-- START BOOTSTRAP CONTAINERS AND COLUMN GRID -->

<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">

    <style>
      .row div {padding: 20px 10px; border: 1px solid;}
    </style>

    <title>Hello, world!</title>
  </head>
  <body>

<!-- BEGIN: Hero Banners - Jumbotron -->

  <!-- this is a full-width hero banner with rounded corners -->
      <div class="jumbotron" style="background-color: #333;">
      </div>

  <!-- this is a fixed-width hero banner with rounded corners -->
      <div class="container">
        <div class="jumbotron" style="background-color: #003b71;">
      </div>
      </div>

  <!-- this is a full-width hero banner with squared corners -->
          <div class="jumbotron jumbotron-fluid" style="background-color: #333;">
              <h1>Welcome to the dojo...</h1>
              <p>A guiding light for the less enlightened...</p>
          </div>

  <!-- this is a fixed-width hero banner with squared corners. I have also used the "bg-info" class to change the background color as well as set the text for white using "text-white" class -->
            <div class="jumbotron jumbotron-fluid bg-info text-white text-center"> <!-- Also set the text to be centered -->
              <div class="container">
                <h1 class="display-1">Welcome to the dojo</h1> <!-- The "display-1" class has been used. The display tag goes to 4 -->
                <p class="lead">A guiding light for the less enlightened...</p> <!-- The "lead" class will set the text for slightly larger than a regular paragraph tag -->
              </div>
          </div>

<!-- END: Hero Banners - Jumbotron -->



<!-- BEGIN: containers, rows, and columns -->

    <div class="container" style="background:skyblue">
        <h1>Fixed container</h1>
    </div>

    <div class="container-fluid" style="background:yellow">
        <h1>Fluid container</h1>
        <div class="container">

          <div class="row" style="background:red">
              <div class="col-sm-6">col-sm-6</div>
              <div class="col-sm-6">col-sm-6</div>
          </div>
        </div>
    </div>


    <div class="container">

      <div class="row" style="background:lightblue">
          <div class="col-sm-6">col-sm-6</div>
          <div class="col-sm-6">col-sm-6</div>
      </div>

      <div class="row" style="background:lightblue">
          <div class="col-md-6">col-md-6</div>
          <div class="col-md-6">col-md-6</div>
      </div>

      <div class="row" style="background:pink"> <!-- this sample will show 2 rows and two columns for "small" (each column is 6 pixels so a totla of 24 pixels) until the browser gets to "large", then it splits them down to 3 columns -->
          <div class="col-sm-6 col-lg-3">col-sm-6 col-lg-3</div>
          <div class="col-sm-6 col-lg-3">col-sm-6 col-lg-3</div>
          <div class="col-sm-6 col-lg-3">col-sm-6 col-lg-3</div>
          <div class="col-sm-6 col-lg-3">col-sm-6 col-lg-3</div>
      </div>

      <div class="row" style="background:yellow"><!-- This sample will keep the widths equal and next to each other no matter what the screen size-->
          <div class="col-3">col-3</div>
          <div class="col-3">col-3</div>
          <div class="col-3">col-3</div>
          <div class="col-3">col-3</div>
      </div>

      <div class="row" style="background:lightblue"> <!-- This is a bootstrap "Flex" property, telling bootstrap to make the columns equal at the "medium" screen setting -->
          <div class="col-md">col-md</div>
          <div class="col-md">col-md</div>
          <div class="col-md">col-md</div>
          <div class="col-md">col-md</div>
      </div>


      <div class="row" style="background:lightblue"> <!-- This is another bootstrap "Flex" property, telling bootstrap to split the difference of what is left (6 cols) for the right and left columns, making each 3 cols at the "medium" screen setting -->
          <div class="col-md">col-md</div>
          <div class="col-md-6">col-md-6</div>
          <div class="col-md">col-md</div>
      </div>


      <div class="row"> <!-- This is another bootstrap "Flex" property, telling bootstrap to split the difference of what is left (6 cols) for the right and left columns, making each 3 cols at the "medium" screen setting -->
          <div class="col-md">col-md</div>
          <div class="col-md-6">col-md-6</div>
          <div class="col-md">col-md</div>
      </div>

      <div class="row justify-content-md-end"> <!-- This is only using a total of 6 cols and making the cols flush right - use "center" in place of "end" to make the content centered -->
          <div class="col-md-2">1 col-md-2</div>
          <div class="col-md-2">2 col-md-2</div>
          <div class="col-md-2">3 col-md-2</div>
      </div>

      <div class="row justify-content-md-end"> <!-- By setting the tag for "order-first" and "order-last", you can change the order of the items - You can also change the order of items by using an integer -->
          <div class="col-md-2 order-last">1 col-md-2</div>
          <div class="col-md-2 order-first">2 col-md-2</div>
          <div class="col-md-2">3 col-md-2</div>
      </div>

      <div class="row justify-content-md-end"> <!-- You can also change the order of items with the "order" tag by using an integer -->
          <div class="col-md-2 order-0">1 col-md-2</div>
          <div class="col-md-2 order-2">2 col-md-2</div>
          <div class="col-md-2 order-1">3 col-md-2</div>
      </div>


    </div>

<!-- END: containers, rows, and columns -->

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
  </body>
</html>


<!-- END BOOTSTRAP CONTAINERS AND COLUMN GRID -->








<!-- START BOOTSTRAP CARDS -->

<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">


    <title>Hello, world!</title>
  </head>
  <body>


<!-- this is a fixed-width hero banner with squared corners. I have also used the "bg-info" class to change the background color as well as set the text for white using "text-white" class -->
<div class="jumbotron jumbotron-fluid bg-info text-white text-center"> <!-- Also set the text to be centered -->
  <div class="container">
    <h1 class="display-1">Welcome to the dojo</h1> <!-- The "display-1" class has been used. The display tag goes to 4 -->
    <p class="lead">A guiding light for the less enlightened...</p> <!-- The "lead" class will set the text for slightly larger than a regular paragraph tag -->
  </div>
</div>


<!-- BEGIN: Cards -->

<div class="container">

  <div class="row">

    <div class="col-md-6 col-lg-3">
        <div class="card h-100"><!-- This is where you set the height to be equal for all cards -->
          <img src="images/1.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/2.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfgsd kjlfhsdkjg hfslkgjhsfl kjdfglj sljsfh sjhgksjdh  gksjfhgskj fgsflkjgh</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/3.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/4.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>
    <div class="col-md-6 col-lg-3">
        <div class="card h-100"><!-- This is where you set the height to be equal for all cards -->
          <img src="images/1.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/2.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfgsd kjlfhsdkjg hfslkgjhsfl kjdfglj sljsfh sjhgksjdh  gksjfhgskj fgsflkjgh</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/3.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>

    <div class="col-md-6 col-lg-3">
        <div class="card h-100">
          <img src="images/4.jpg" class="card-img-top img-fluid" /><!-- Place this outside of the "card-body" so that there is no padding -->
          <div class="card-body">
            <h3 class="card-title">Node.js Training</h3>
            <p>dsf gsdfjgh dfsjhgs hdfg sdfhjg dfjkhgdfs khgf dfghjg djhgfdjl dfj gsdfjksdfg</p>
          </div>
        </div>
    </div>

  </div>

</div>


<!-- END: of the cards themselves -->



<!-- Optional JavaScript -->
<!-- jQuery first, then Popper.js, then Bootstrap JS -->
<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
</body>
</html>


<!-- END BOOTSTRAP CARDS -->










<!-- START BOOTSTRAP NAVIGATION -->

<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">


    <title>Hello, world!</title>
  </head>
  <body>

<nav class="navbar navbar-expand-sm bg-info navbar-dark"><!--Set the navbar-expand-sm to md to have the menu collapse into the haburger menu at tablet size-->
  <div class="container">
      <button class="navbar-toggler" data-toggle="collapse" data-target="#mainNav"><!--data-toggle tells bootstrap to use a toggle menu and data-target tells bootstrap what to use th functions on - The ID is set on line 21 -->
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="mainNav">
          <div class="navbar-nav">
            <a class="nav-item nav-link active" href="#">Home</a>
            <a class="nav-item nav-link" href="#">About</a>
            <a class="nav-item nav-link" href="#">Training</a>
            <a class="nav-item nav-link" href="#">Contact</a>
          </div>
      </div>


  </div>



</nav>


<div class="container">
<div class="row">

  <h2 class="display-4 text-center py-5 my-4">Meet the Speakers</div><!--the "py-5" and "pm-4" ads padding and margin above and below. To do right and left, use "px-5" and "mx-4" (setting the numerical values to what you want)-->

  <nav class="nav justify-content-center nav-pills flex-column flex-md-row">
    <a class="nav-link active" href="#ninja" data-toggle="tab">The Net Ninja</a>
    <a class="nav-link" href="#wizard" data-toggle="tab">The Web Wizard</a>
    <a class="nav-link" href="#captain" data-toggle="tab">Captain Code</a>
    <a class="nav-link" href="#avenger" data-toggle="tab">The Angular Avenger</a>
  </nav>

  <div class="tab-content py-5">


    <div class="tab-pane active" id="ninja">
      <h3>The Net Ninja</h3>
      <p>dfhg jdfglkdjf hgldfj ldfjhgldfkj gdfljg dfkjg dfkj gdfsljkgdfs ljkdfkj dflkgj dflgjdfhslgkj dlkjghfd jdfhsgkj dfsh glfkjhflkjg hdflkjgdf lkjgdhf kljdfhgk dfjh lkjdhf kjgh dflkjg hdflkjg hdflkgj hdflkjg dflkj ghldf kjhgldfkj hlkjghdfg lk.</p>
    </div>

    <div class="tab-pane" id="wizard">
      <h3>The Web Wizard</h3>
      <p>dfhg jdfglkdjf hgldfj ldfjhgldfkj gdfljg dfkjg dfkj gdfsljkgdfs ljkdfkj dflkgj dflgjdfhslgkj dlkjghfd jdfhsgkj dfsh glfkjhflkjg hdflkjgdf lkjgdhf kljdfhgk dfjh lkjdhf kjgh dflkjg hdflkjg hdflkgj hdflkjg dflkj ghldf kjhgldfkj hlkjghdfg lk.</p>
    </div>

    <div class="tab-pane" id="captain">
      <h3>Captain Code</h3>
      <p>dfhg jdfglkdjf hgldfj ldfjhgldfkj gdfljg dfkjg dfkj gdfsljkgdfs ljkdfkj dflkgj dflgjdfhslgkj dlkjghfd jdfhsgkj dfsh glfkjhflkjg hdflkjgdf lkjgdhf kljdfhgk dfjh lkjdhf kjgh dflkjg hdflkjg hdflkgj hdflkjg dflkj ghldf kjhgldfkj hlkjghdfg lk.</p>
    </div>

    <div class="tab-pane" id="avenger">
      <h3>The Angular Avenger</h3>
      <p>dfhg jdfglkdjf hgldfj ldfjhgldfkj gdfljg dfkjg dfkj gdfsljkgdfs ljkdfkj dflkgj dflgjdfhslgkj dlkjghfd jdfhsgkj dfsh glfkjhflkjg hdflkjgdf lkjgdhf kljdfhgk dfjh lkjdhf kjgh dflkjg hdflkjg hdflkgj hdflkjg dflkj ghldf kjhgldfkj hlkjghdfg lk.</p>
    </div>

  </div>

</div>
</div>


      <!-- Optional JavaScript -->
      <!-- jQuery first, then Popper.js, then Bootstrap JS -->
      <script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
      <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
      <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
  </body>
</html>


<!-- END BOOTSTRAP NAVIGATION -->