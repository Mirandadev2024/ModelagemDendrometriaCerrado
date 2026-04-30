library(ggplot2)
library(readxl)
library(dplyr)
library(scatterplot3d)
library(Metrics)
library(lmtest)

dados <- read_xlsx("dados.xlsx")
head(dados)

#plotaremos a altura total pelo diâmetro da base (D30cm) e pelo DAP
dados <- dados %>%
  mutate(
    Height = as.numeric(Height),
    `Extra D` = as.numeric(`Extra D`),
    DBH0 = as.numeric(DBH0)
  ) %>%
  mutate(
    Height = ifelse(
      is.na(Height),
      mean(Height, na.rm = TRUE),
      Height
    )
  )

# Layout
par(mfrow = c(1,2), mar = c(4,4,2,1), pch = 1, col = "darkgreen")

# Altura vs Diâmetro da base
plot(
  dados$`Extra D`, dados$Height,
  xlab = "Diâmetro da base (D30cm)",
  ylab = "Altura",
  main = "Altura vs D30cm"
)
abline(lm(Height ~ `Extra D`, data = dados), col = "red", lwd = 2)

# Altura vs DAP
plot(
  dados$DBH0, dados$Height,
  xlab = "DAP",
  ylab = "Altura",
  main = "Altura vs DAP"
)
abline(lm(Height ~ DBH0, data = dados), col = "red", lwd = 2)

# Layout
par(mfrow = c(1,2))

dados2 <- dados %>%
  dplyr::mutate(
    DBH0_log = log(DBH0 + 1),
    ExtraD_log = log(`Extra D` + 1),
    Height_log = log(Height + 1)
  )

plot(dados2$DBH0_log, dados2$Height_log, xlab = "log( Diâmetro à altura do peito +1)", ylab = " log(Altura + 1)", main = "Ajuste log. DAP vs. altura")
abline(lm(Height_log ~ DBH0_log, data = dados2), col = "blue")

plot(dados2$ExtraD_log, dados2$Height_log, xlab = "log(Diâmetro à 30cm +1)", ylab = "log(Altura +1)", main = " Ajuste log D30cm vs. altura")
abline(lm(Height_log ~ ExtraD_log, data = dados2), col = "blue")

#ajuste log transformado em 3d
ggplot(dados2, aes(x = DBH0_log, y = ExtraD_log, color = Height_log)) +
  geom_point() +
  scale_color_viridis_c() +
  labs(
    x = "log(Diâmetro à altura do peito +1)",
    y = "log(Diâmetro a 30cm + 1)",
    color = "log(Altura +1)"
  )

# Layout 2
par(mfrow = c(1,1))

#vamos usar as variáveis originais pois log não melhorou muito o ajuste
#aplicamos scale() para um melhor ajuste dos eixos
s3d <- scatterplot3d(
  scale(dados$DBH0),
  scale(dados$`Extra D`),
  scale(dados$Height),
  pch = 16,
  color = "blue",
  xlab = "DAP",
  ylab = "",
  zlab = "Altura",
  main = "Altura vs. D30cm e DAP"
)

# converter coordenadas 3D -> 2D
coords <- s3d$xyz.convert(
  x = 6, 
  y = 15, 
  z = 0
)

# agora sim, texto na horizontal para D30cm
text(coords$x +1, coords$y-1.7, "Diâmetro a 30cm", pos = 1, col="black", srt = 35)

#valores muito baixos de DAP foram associados a altos valores de altura (precisamos filtrar esses outliers)
#para isso, selecionamos DAP >5cm

dados_dapmaior_5cm <- dados %>% filter(DBH0 >5)


s3d_outliersfiltrados <- scatterplot3d(
  scale(dados_dapmaior_5cm$DBH0),
  scale(dados_dapmaior_5cm$`Extra D`),
  scale(dados_dapmaior_5cm$Height),
  pch = 16,
  color = "blue",
  xlab = "DAP sem outliers",
  ylab = "",
  zlab = "Altura",
  main = "Altura vs. D30cm e DAP"
)

# converter coordenadas 3D -> 2D
coords_outliersfiltrados <- s3d_outliersfiltrados$xyz.convert(
  x = 6, 
  y = 15, 
  z = 0
)

# agora sim, texto na horizontal para D30cm
text(coords_outliersfiltrados$x +2, coords$y-2.7, "Diâmetro a 30cm", pos = 1, col="black", srt = 35)


#apenas se quisermos rotacionar o gráfico para ver o ajuste de diferentes ângulos
#library(plotly)

#plot_ly(
#  dados_dapmaior_5cm,
#  x = ~DBH0,
#  y = ~`Extra D`,
#  z = ~Height,
#  type = "scatter3d",
#  mode = "markers"
#)

#relação par a par, a fim de detectar colinearidade entre variáveis independentes
pairs(dados_dapmaior_5cm[, c("Height", "Extra D", "DBH0")],
      main = "Relação entre Altura, D30cm e Diâmetro a altura do peito")

#################detecção de colinearidade################
#correlação de 0.69 (valor relativamnte alto, como bem mostra o gráfico. 
#Ainda assim, vamos usar as duas variáveis)
sink("resultados.txt", append = T)
cat("correlação par a par entre as variáveis independentes")
cor(dados_dapmaior_5cm$DBH0, dados_dapmaior_5cm$`Extra D`)
#################testagem dos modelos#####################
modelo <- lm(Height ~ `Extra D` + DBH0, data = dados_dapmaior_5cm)
summary(modelo)

cat("Intervalo de confiança para as variáveis independentes: \n")
cat("Diâmetro à altura do peito: \n")
confint(modelo, 'DBH0', level = 0.95)
cat("Diâmetro a 30 cm: \n")
confint(modelo, "`Extra D`", level = 0.95)

#medida do erro do modelo
cat("Medida de erro percentual do modelo: \n")
erro <- mape(Height, modelo$fitted.values)
print(erro *100)
sink()
#distâncias de cook (medida de influência dos pontos no modelo)
cooks.distance(modelo)
sort(cooks.distance(modelo), decreasing = T)

sink("resultados.txt", append = T)
#testando independência entre os resíduos
#os dados tem ordem espacial, então é importante saber se os resíduos estão relacionados
cat("resultados do teste de Durbin-Watson (correlação entre os resíduos: \n")
dwtest(modelo)
sink()
#plot do modelo
plot(modelo)

#testando normalidade dos resíduos
hist(residuals(modelo), main = "Histograma de resíduos")

res_pad <- rstandard(modelo) 

qqnorm(res_pad, main = "Q-Q plot dos quantis teóricos vs. resíduos padronizados",
       pch = 1, col = "blue")
qqline(res_pad, col = "blue", lwd = 2)

modelo <- lm(Height ~ `Extra D` + DBH0, data = dados_dapmaior_5cm)

#fazendo uma previsão de altura
#dá erro dessa forma:
novo <- data.frame(
  DBH0 = 15,
  `Extra D` = 20
)

#está dando inconsistência de nomes entre o modelo e os dados novos para previsão
names(dados_dapmaior_5cm)
colnames(model.matrix(modelo))
names(novo)
setdiff(names(model.frame(modelo)), names(novo))

novo <- model.frame(modelo)[1, ]
names(novo)
novo$DBH0 <- 15
novo$`Extra D` <- 20
#agora para confirmar se os nomes estão de acordo com o do modelo
names(novo)
sink("resultados.txt", append = T)
cat("previsão para 15cm de DBH0 e 20 de D30cm: \n")
predict(modelo, newdata = novo, interval = "confidence")
cat("Vê-se que a previsão de 1.7 não foi muito boa. O modelo tem um erro alto")



