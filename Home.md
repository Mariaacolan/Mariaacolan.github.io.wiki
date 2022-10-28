<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trabajofinal</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-Zenh87qX5JnK2Jl0vWa8Ck2rdkQ2Bzep5IDxbcnCeuOxjzrPF/et3URy9Bv1WTRi" crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-OERcA2EqjJCMA+/3y+gxIOqMEjwtxJY7qPCqsdltbNJuaOe923+mo//f6V8Qbsw3" crossorigin="anonymous"></script>


    <style>
    h3{
        color: red;
        text-align: center;  
    }



    body {

background-color: rgb(225, 206, 241);




}

    </style>
</head>
<body>
    
    <h3>Postulación a empleo</h3>


    <form>
        <label for="Nombre">Nombre y Apellidos completos:</label>
        <input type="text" name="Nombre" id="Nombre">
        <br><br>
    
    <br><br>
    <label for="Fecha">Fecha Nacimiento:</label>
    <input type="date" name="Fecha" id="Fecha">
    <br><br>
    <form>
        <label for="mail">Correo:</label>
        <input type="email" name="mail" id="mail" required>
        <br>
       
    </form>
    <br><br>

    <label for="favColor">Color favorito:</label>
    <input type="color" name="favColor" id="favColor">
    <br><br>

    <label for="myFile">Agregar C.V.:</label>
    <input type="file" name="myFile" id="myFile">
    <br><br>
    

    <br><br>
    <label for="Area">Área a desempeñarse</label>
    <select name="Area" id="Area">
        <option value="00">Curso de inglés</option>
        <option value="01" selected>Curso de computación</option>
        <option value="02">Curso de Baile</option>
        <option value="02">Curso de Arte</option>
    </select>
    <br><br>
    <label for="desc">Descripcion de la persona :</label>
    <textarea name="desc" id="desc" cols="20" rows="8"></textarea>
    <br>
<br>
    <input type="submit" value="Enviar">



    <div class="container-fluid p-8 bg-primary text-white text-center">
        <h1>Titulo titulo titulo</h1>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
    </div>

    <div class="container mt-4">
        <div class="row">
            <div class="col-sm-8 border">
                <h3>Primer tema</h3>
                <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit...</p>
                <p>Tempore soluta, ipsa distinctio animi quam repellat accusantium porro, doloremque, doloribus eligendi dicta eius aspernatur excepturi dolore. Architecto eum autem adipisci pariatur?</p>
            </div>
            <div class="col-sm-8 border">
                <h3>Segundo tema</h3>
                <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit...</p>
                <p>Tempore soluta, ipsa distinctio animi quam repellat accusantium porro, doloremque, doloribus eligendi dicta eius aspernatur excepturi dolore. Architecto eum autem adipisci pariatur?</p>
            </div>
            <div class="col-sm-8 border">
                <h3>Tercer tema</h3>
                <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit...</p>
                <p>Tempore soluta, ipsa distinctio animi quam repellat accusantium porro, doloremque, doloribus eligendi dicta eius aspernatur excepturi dolore. Architecto eum autem adipisci pariatur?</p>
            </div>
        </div>
    </div>

    <br>
    <br>

    <div class="accordion" id="iAcordion">
        <div class="accordion-item">
            <h2 class="accordion-header" id="iUno">
                <button class="accordion-button" type="button"
                    data-bs-toggle="collapse" data-bs-target="#iPanel1"
                    aria-expanded="true" aria-controls="iPanel1">
                    Tema principal       
                </button>

            </h2>
            <div id="iPanel1" class="accordion-collapse collapse show"
                aria-labelledby="iUno" data-bs-parent="#iAcordion">
                <div class="accordion-body">
                    Lorem ipsum dolor, sit amet consectetur adipisicing elit. Illum dolore ipsam veritatis perferendis quis ipsum rerum aperiam corrupti porro! Nisi laborum ipsam unde, architecto nihil est cumque. Accusantium, saepe minus.
                </div>
            </div>
        </div>


        <br>
        <br>

        <div class="container">

            <div id="carouselExampleCaptions" class="carousel slide" data-bs-ride="carousel">
                <div class="carousel-indicators">
                  <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
                  <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="1" aria-label="Slide 2"></button>
                  <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="2" aria-label="Slide 3"></button>
                  <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="3" aria-label="Slide 4"></button>
                </div>
                <div class="carousel-inner">
                  <div class="carousel-item active">
                    <img src="img/slashyaxl.jpg" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                      <h5>Axl Rose Y Slah </h5>
                      <p>Músicos Americano-Británico.</p>
                    </div>
                  </div>
                  <div class="carousel-item">
![barry](https://images.squarespace-cdn.com/content/v1/56858337cbced60d3b293aef/1597588441811-SQOGL96MYM0056BHE7WX/BarryGibb_NowVoyager_crop_16x9.jpg)

                    <img src="img/barry.jpg" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                      <h5>Barry Gibb</h5>
                      <p>Músico Británico.</p>
                    </div>
                  </div>
                  <div class="carousel-item">

                    <img src="img/Jon.jpg" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                      <h5>Jon Bon Jovi</h5>
                      <p>Músico Americano.</p>
                    </div>
                  </div>
                  <div class="carousel-item">
                  
  <img src="img/rod.jpg" class="d-block w-100" alt="...">
                    <div class="carousel-caption d-none d-md-block">
                      <h5>Rod Stewart </h5>
                      <p>Músico Británico.</p>
                    </div>
                  </div>
                </div>
                <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="prev">
                  <span class="carousel-control-prev-icon" aria-hidden="true"></span>
                  <span class="visually-hidden">Previous</span>
                </button>
                <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="next">
                  <span class="carousel-control-next-icon" aria-hidden="true"></span>
                  <span class="visually-hidden">Next</span>
                </button>
              </div>
    
        </div>








</body>
</html>











