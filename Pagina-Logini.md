`<!doctype html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, user-scalable=no, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>API Aneel CP</title>

    <link rel="stylesheet" href="{{ asset('css/all.css') }}">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.96.1/css/materialize.min.css">

    <script src="{{ asset('js/all.js') }}"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/trianglify/0.4.0/trianglify.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/0.96.1/js/materialize.min.js"></script>
</head>
<body>
<script>
    var pattern = Trianglify({
        width: window.innerWidth,
        height: window.innerHeight,
        x_colors: 'Greens',
        y_colors: 'match_x',
    });
    document.body.appendChild(pattern.canvas())
</script>
<div class="section"></div>


<main>
    <center>
        <img class="responsive-img logo-img" src="/img/img_logo_delos.png" />

        <div class="container">
            <div class="z-depth-1 row container-login animated bounceIn">

                {!! Form::open(['route' => ['auth.attempt'], 'method' => 'POST', 'class' => 'col s12', 'style' => 'padding:1px; width: 100%;']) !!}
                <div class="row">
                    <div class="input-field col s12 center">
                        <h4>Delos API Aneel CP</h4>
                    </div>
                </div>

                    <div class='row'>
                        <div class='input-field col s12'>
                            {!! Form::email('email', '', ['class' => 'validate', 'id' => 'email', 'required']) !!}
                            {!! Form::label('email', 'Email', ['class' => 'left-align']) !!}
                        @if (count($errors) > 0)
                            @if($errors->first() == 'Usuário(a) não encontrado(a)')
                                    <p class="red-text">{{$errors->first()}}</p>
                                @endif

                                @if($errors->first() == 'email deve ser um endereço de e-mail válido.')
                                        <p class="red-text">{{$errors->first()}}</p>
                                    @endif
                            @endif
                        </div>
                    </div>
                    <div class='row'>
                        <div class='input-field col s12'>
                                <input type="password" name="password" class="validate" id="password" required="required">
                            {!! Form::label('password', 'Senha', ['class' => 'left-align']) !!}
                            @if (count($errors) > 0)
                                @if($errors->first() == "password deve ter no mínimo 6 caracteres.")
                                    <p class="red-text">{{$errors->first()}}</p>
                                @endif

                                @if($errors->first() == "Senha inválida")
                                    <p class="red-text">{{$errors->first()}}</p>
                                @endif

                            @endif
                        </div>
                        <label style='float: right;'>
                            <a class='extend-login'><b>Forgot Password?</b></a>
                        </label>
                    </div>

                    <center>
                        <div class='row'>
                            <button type='submit' name='btn_login' class='col s12 btn btn-large waves-effect green darken-4'>Login</button>
                        </div>
                        <a href="{{route('password.reset')}}" class="right bold" style="margin-top: 3px">Esqueceu a sua senha ?</a>
                        <p>
                            <input type="checkbox" name="remember" id="test5" />
                            <label for="test5" class="grey-text text-darken-3 bold">Lembre-me</label>
                        </p>
                        <br>
                    </center>
                {!! Form::close() !!}
            </div>
        </div>
    </center>

    <div class="section"></div>
    <div class="section"></div>
</main>
<hr>
<footer>
    <div class="center">
        <p>&copy; {{ date("Y") }} - Delos Serviços e Sistemas - Api Aneel</p>
    </div>
</footer>
<script>
    $(document).ready(function() {
        // the "href" attribute of .modal-trigger must specify the modal ID that wants to be triggered
        $('.modal-trigger').leanModal();
        var height = $(document).height();
        $('canvas').css('height', height);
    });
</script>
</body>
</html>`