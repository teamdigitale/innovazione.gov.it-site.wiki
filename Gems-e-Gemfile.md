Ogni progetto generato con `Middleman` ha un Bundler `Gemfile` dove vengono specificati le dependencies (Ruby librerie e plugins) o "gems" del progetto. I gem sono delle estensioni in Ruby che possono essere aggiunte al progetto con l'inserimento del nome e versione della `gem` dentro il `Gemfile` e l'istallazione tramite il commando `bundle install`.

Infatti, siccome lo stesso `Middleman` è una `gem` di Ruby, essa viene definita (insieme alla versione di Middleman in uso) nel `Gemfile`. Tutte le altre librerie e plugins `gem` in uso dentro il progetto si trovano nel `Gemfile`. Per maggiori informazioni sul `Gemfile` nei progetti `Middleman` vedere https://middlemanapp.com/basics/start-new-site#main

