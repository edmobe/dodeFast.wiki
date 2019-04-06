Program ---> statement
statement ---->INICIO  DOS_PUNTOS LBRACK block RBRACK SEMMICOLOM DecFunc
block ----> declaracion bloque | func_call bloque | func_expr bloque | e
declaracion ----> expression SEMMICOLOM | var_assign
DecFunc ---> ProcDec SEMMICOLOM DecFunc | e
ProcDec ---> PROC var LPARENTHESIS parametros RPARENTHESIS LBRACK func_bloque RBRACK
parametros ---> parametro parametros | COLON parametro parametros | expression | e
func_bloque ---> func_decl INICIO LBRACK func_expr RBRACK FINAL SEMMICOLOM
func_decl --->  var_assign func_decl | e
func_expr ---> funciones func_expr | loops func_expr | e
funciones ---> Ini | Inc | Dec | Mover | Aleatorio | Condicion 
Condicion ---> EnCasoA | EnCasoB 
loops---> repita | desde 
repita ---> REPITA LBRACK func_expr RBRACK HASTAENCONTRAR evaluation SEMMICOLOM
desde ---> DESDE var EQ expression  HASTA  expression HAGA LBRACK func_expr RBRACK FINDESDE SEMMICOLOM

