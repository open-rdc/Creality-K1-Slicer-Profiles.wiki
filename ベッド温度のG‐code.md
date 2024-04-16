K1 MAXにおいてはレベリングをする時にはベッド温度が低いままである．しかし印刷をする際にはベッド温度が高くなるため，レベリングの効果が限定的になる．それを対策するために，ベッド温度を高くするG-codeをK1 MAXに与える．また本wikiページの目的はその手順を示すことである．

## プリセットを編集を選択
![image](https://github.com/open-rdc/Creality-K1-Slicer-Profiles/assets/91714744/050a655a-faeb-4ef1-b4e3-a701aa5d226e)

## プリンタG-codeを選択
### 書き換えを行う．
### オリジナル
![image](https://github.com/open-rdc/Creality-K1-Slicer-Profiles/assets/91714744/57a60d93-21a5-48e6-829f-a1f6845f309e)

### 変更後
![image](https://github.com/open-rdc/Creality-K1-Slicer-Profiles/assets/91714744/d85cafae-aef7-4269-b2ff-5c657ded2b1f)

書き換え後のG-code
```
M140 S0
M104 S0 
M190 S[bed_temperature_initial_layer_single]
G4 P300000
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

詳細は[本issues](https://github.com/open-rdc/Creality-K1-Slicer-Profiles/issues/12#issuecomment-2026813512)を参照のこと