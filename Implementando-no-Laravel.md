Para implementar essa biblioteca no Laraval 5.x (não é a melhor maneira de se fazer isso, mas funciona):
1 - Altere o composer.json e adicione no require a seguinte linha: "phpsc/pagseguro": "dev-master"
    `"require": { \n
        "php": ">=5.5.9",
        "laravel/framework": "5.1.*",
        "phpsc/pagseguro": "dev-master"
    },`