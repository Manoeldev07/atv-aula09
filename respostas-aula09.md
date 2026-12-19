/* Alvo: informações auxiliares.
   Intenção: destacar o texto sem alterar tamanho, itálico ou altura de linha. */
.metadados {
  font-weight: 700;
}

/* Alvo: etiquetas.
   Intenção: deixar as letras maiúsculas e aumentar discretamente o espaçamento. */
.selo {
  text-transform: uppercase;
  letter-spacing: .04em;
}

/* Alvo: primeiro cartão da programação.
   Intenção: destacá-lo com uma sombra um pouco mais evidente que as demais. */
#programacao .atividade:first-of-type {
  box-shadow: 0 5px 15px 0 rgb(23 40 59 / 22%);
}

/* Alvo: título curto e código longo.
   Intenção: controlar o excesso de texto sem prejudicar a leitura. */
.titulo-curto {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.codigo-longo {
  overflow-wrap: anywhere;
}