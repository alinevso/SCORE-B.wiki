## 3. Data Understanding / Entendimento dos Dados

Segue um trecho do código em R usado para carregar, explorar e integrar os dados:

```r
#--------------------------------------------------
# Carregando os dados
cscore <- read.csv("C:\\Users\\cscore\\cscore.csv")
csbank <- read.csv("C:\\Users\\bank\\bank.csv")
cssin <- read.csv("C:\\Users\\sin\\sin.csv")
cseducation <- read.csv("C:\\Users\\education\\education.csv")
csshabits <- read.csv("C:\\Users\\consuption\\consuption.csv")

#--------------------------------------------------
# Conhecendo os dados
str(cscore)
str(csbank)
str(cssin)
str(cseducation)
str(csshabits)

#---------------------------------------
# Análise descritiva
summary(cscore)
summary(csbank)
summary(cssin)
summary(cseducation)
summary(csshabits)

#------------------------------------------------------
# Integração dos dados em um único dataframe
csintegrated_DF <- data.frame(
  cscore$cscore, 
  csbank$accounttype, 
  cssin$sin, 
  cssin$income, 
  cseducation$educationlevel,
  csshabits$smiscellaneous, 
  csshabits$seducation,
  csshabits$sgames, 
  csshabits$sclothing,
  csshabits$shealth, 
  csshabits$shousehold,
  csshabits$sfood, 
  csshabits$stransportation,
  csshabits$sshelter
)
