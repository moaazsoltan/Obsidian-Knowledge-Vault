---
aliases: 82c7f264-bccd-45f5-82bb-0b2d4da96b7f
modified: 2026-02-17 11:16:08
---
##### style.scss
```scss
// Logo Colours

$google_blue: #4285f4;

$google_red:   #ea4335;

$google_yellow: #fbbc05;

$google_green: #34a853;

  

%logo_attributes {

    display: inline-block;

    margin: 0;

    font-size: 4em; /* Adjust the size as needed */

    font-family: Arial, Helvetica, sans-serif;

}

  

#g_logo, #g_logo_2 {

    @extend %logo_attributes;

    color: $google_blue;

}

  

#o_logo_1, #e_logo {

    @extend %logo_attributes;

    color:$google_red;

}

  

#o_logo_2 {

    @extend %logo_attributes;

    color: $google_yellow;

}

#l_logo {

    @extend %logo_attributes;

    color:$google_green;

}

  

#logo_div {

    text-align: center;

    padding: 20px;

  

    @media (min-width: 500px) {

        margin-top: 100px;

    }

    @media (max-width: 499px) {

        margin-top: 90px;

    }

}

  

#logo_div_for_advacned_search {

    text-align: left;

    padding: 5px;

    font-size: 6px;

  

    @media (min-width: 500px) {

        margin-top: 10px;

    }

    @media (max-width: 499px) {

        margin-top: 10px;

    }

}

  

#image_search_link, #advanced_search_link {

    text-align: right;

    display: inline-block;

    margin-top: 15px;

}

  

#image_search_link {

    margin-right: 40px;

}

  

#advanced_search_link {

    margin-right: 20px;

}
```
##### style.css
```css
#g_logo, #g_logo_2, #o_logo_1, #e_logo, #o_logo_2, #l_logo {

  display: inline-block;

  margin: 0;

  font-size: 4em;

  /* Adjust the size as needed */

  font-family: Arial, Helvetica, sans-serif; }

  

#g_logo, #g_logo_2 {

  color: #4285f4; }

  

#o_logo_1, #e_logo {

  color: #ea4335; }

  

#o_logo_2 {

  color: #fbbc05; }

  

#l_logo {

  color: #34a853; }

  

#logo_div {

  text-align: center;

  padding: 20px; }

  @media (min-width: 500px) {

    #logo_div {

      margin-top: 100px; } }

  @media (max-width: 499px) {

    #logo_div {

      margin-top: 90px; } }

  

#logo_div_for_advacned_search {

  text-align: left;

  padding: 5px;

  font-size: 6px; }

  @media (min-width: 500px) {

    #logo_div_for_advacned_search {

      margin-top: 10px; } }

  @media (max-width: 499px) {

    #logo_div_for_advacned_search {

      margin-top: 10px; } }

  

#image_search_link, #advanced_search_link {

  text-align: right;

  display: inline-block;

  margin-top: 15px; }

  

#image_search_link {

  margin-right: 40px; }

  

#advanced_search_link {

  margin-right: 20px; }

  

/*# sourceMappingURL=style.css.map */
```
##### index
```html
<!DOCTYPE html>

<html lang="en">

    <head>

        <title>Search</title>

        <!-- Import Style Sheet -->

        <link rel="stylesheet" href="style.css">

        <!-- Bootstrap Import -->

        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">

        <meta name="viewport" content="width=device-width, initial scale=1.0">

        <!-- Favicon -->

        <link rel="icon" href="search/static/favicon.png" type="image/png" sizes="16x16">

    </head>

    <body>

        <!-- <div id="" class="container">

            <div class="row justify-content-right">

                <div class="col-lg-4 col-sm-8">

            <a id="image_search_link" href="#">Image</a> <a id="advanced_search_link"href="#">ِAdvanced Search</a>

                </div>

            </div>

        </div>   -->

  
  
  

        <div style="text-align: right;">

            <a id="image_search_link" href="index_2.html">Image</a><a id="advanced_search_link"href="index_3.html">Advanced Search</a>

        </div>

  
  

        <!-- Google Logo-->

        <div id="logo_div" class="container">

            <div class="row">

                <div class="col-lg-12 col-sm-12">

                    <p id="g_logo" class="g_logo">G</p>

                    <p id="o_logo_1">O</p>

                    <p id="o_logo_2">O</p>

                    <p id="g_logo_2">G</p>

                    <p id="l_logo">L</p>

                    <p id="e_logo">E</p>

                </div>

            </div>

        </div>

  

        <!-- Search bar -->

        <!-- <div id="search_bar_div" class="container text-center">

            <div class="row justify-content-center">

                <div class="col-lg-4 col-sm-8">

                    <form action="https://www.google.com/search">

                        <input class="form-control text-center" type="text" name="q">

                        <br>

                        <input class="btn btn-primary" type="submit" value="Google Search">

                        <input type="hidden" name="btnl" value="I'm Feeling Lucky">

                        <input class="btn btn-primary" type="submit" value="I'm Feeling Lucky">

                    </form>

                </div>

            </div>

        </div>

         -->

         <div id="search_bar_div" class="container text-center">

            <div class="row justify-content-center">

                <div class="col-lg-4 col-sm-8">

                    <form action="https://www.google.com/search" method="get">

                        <input class="form-control text-center" type="text" name="q" placeholder="Search..." style="margin-bottom: 10px;">

                        <input class="btn btn-primary" name="q" type="submit" value="Google Search">

                        <input class="btn btn-primary" name="btnI" type="submit" value="I'm Feeling Lucky">

                    </form>

                </div>

            </div>

        </div>

  
  
  

    </body>

</html>
```
##### index 2
```html
<!DOCTYPE html>

<html lang="en">

    <head>

        <title>Search</title>

        <!-- Import Style Sheet -->

        <link rel="stylesheet" href="style.css">

        <!-- Bootstrap Import -->

        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">

        <meta name="viewport" content="width=device-width, initial scale=1.0">

        <!-- Favicon -->

        <link rel="icon" href="search/static/favicon.png" type="image/png" sizes="16x16">

    </head>

    <body>

        <!-- <div id="" class="container">

            <div class="row justify-content-right">

                <div class="col-lg-4 col-sm-8">

            <a id="image_search_link" href="#">Image</a> <a id="advanced_search_link"href="#">ِAdvanced Search</a>

                </div>

            </div>

        </div>   -->

  
  
  

        <div style="text-align: right;">

            <a id="image_search_link" href="index.html">Search</a><a id="advanced_search_link"href="index_3.html">Advanced Search</a>

        </div>

  
  

        <!-- Google Logo-->

        <div id="logo_div" class="container">

            <div class="row">

                <div class="col-lg-12 col-sm-12">

                    <p id="g_logo" class="g_logo">G</p>

                    <p id="o_logo_1">O</p>

                    <p id="o_logo_2">O</p>

                    <p id="g_logo_2">G</p>

                    <p id="l_logo">L</p>

                    <p id="e_logo">E</p>

                </div>

            </div>

        </div>

  
  
  

            <!-- Search bar -->

            <div id="search_bar_div" class="container text-center">

                <div class="row justify-content-center">

                    <div class="col-lg-4 col-sm-8">

                        <form action="https://www.google.com/search">

                            <input  class="form-control text-center" type="text" name="q" id="box">

                            <input type="hidden" name="tbm" value="isch">

                            <br>

                            <input class="btn btn-primary" type="submit" value="Image Search" >

                            </form>

                    </div>

                </div>

            </div>

  

    </body>

</html>
```
##### Index 3
```html
<!DOCTYPE html>

<html lang="en">

    <head>

        <title>Search</title>

        <!-- Import Style Sheet -->

        <link rel="stylesheet" href="style.css">

        <!-- Bootstrap Import -->

        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">

        <meta name="viewport" content="width=device-width, initial scale=1.0">

        <!-- Favicon -->

        <link rel="icon" href="search/static/favicon.png" type="image/png" sizes="16x16">

    </head>

    <body>

  

        <div style="text-align: right;">

            <a id="image_search_link" href="index.html">Search</a><a id="advanced_search_link"href="index_2.html">Image Search</a>

        </div>

  
  

        <!-- Google Logo-->

        <div id="logo_div_for_advacned_search" class="container">

            <div class="row">

                <div class="col-lg-12 col-sm-12">

                    <p id="g_logo" class="g_logo">G</p>

                    <p id="o_logo_1">O</p>

                    <p id="o_logo_2">O</p>

                    <p id="g_logo_2">G</p>

                    <p id="l_logo">L</p>

                    <p id="e_logo">E</p>

                </div>

            </div>

        </div>

  

        <!-- Advanced Search bar-->

        <div class="container" style="text-align: left;">

  

            <div>Find Pages with... </div>

            <br>

            <form action="https://www.google.com/search">

                <div class="row">

  

                    <div class="col-3">

                        <p>all these words:</p>

                    </div>

  

                    <div class="col-4">

                        <input  type="text" name="q" id="box" style="margin-top: 10;" class="w-100">

                    </div class="col-auto">

  

                    <div class="col-auto">

                        <p>Type the important words: tri-colour rat terrier</p>

                    </div class="col-auto">

                </div>

  

                <div class="row">

                    <div class="col-3">

                        <p>this exact word or phrase:</p>

                    </div>

                    <div class="col-4">

                        <input type="text" name="as_epq" id="box" class="w-100">

                    </div>

                    <div class="col">

                        <p>Put exact words in quotes: "rat terrier"</p>

                    </div>

                </div>

                <div class="row">

  

                    <div class="col-3">

                        <p>any of these words:</p>

                    </div>

  

                    <div class="col-4">

                        <input type="text" name="as_oq" id="box" class="w-100">

                    </div>

  

                    <div class="col">

                        <p>Type OR between all the words you want: miniature OR standard</p>

                    </div class="col-auto">

                </div>

  

                <div class="row">

                    <div class="col-3">

                        <p>this exact word or phrase:</p>

                    </div>

  

                    <div class="col-4">

                        <input type="text" name="as_epq" id="box" class="w-100">

                    </div>

  

                    <div class="col">

                        <p>Put a minus sign just before words that you don't want: -rodent, -"Jack Russell"</p>

                    </div>

                </div>

  
  

                <div class="row">

  

                    <div class="col-3">

                        numbers ranging from:

                    </div>

  

                    <div class="col-4">

                        <div class="d-flex">

                            <input type="number" name="as_nlo" id="box">

                            <span class="mx-2 align-self-center">to</span>

                            <input type="number" name="as_nhi" id="box">

                        </div>

                    </div>

                    <div class="col-5">

                        <p>Put two full stops between the numbers and add a unit of measurement: 10..35 kg, £300..£500, 2010..2011</p>

                    </div>

  

                </div>

  

                <input class="btn btn-primary" type="submit" value="Advanced Search" style="text-align: right;align-items: right; margin-top: 20px;">

            </form>

  

        </div>

  

    </body>

</html>
```