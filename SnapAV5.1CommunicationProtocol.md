# SnapAV5.1 通讯交互协议
## release note


| version  | content | changelist |  author |  date |
| -------- | -------- | -------- |-------- | -------- |
|V1.0	|定义初始协议|	定义input/output、configure界面的交互协议| jan|20191125|
|V1.1	|更新协议|	定义master、ARC、bluetooth相关的交互协议| jan|20200305|
|V1.2	|更新协议|	增加Ovrc配置相关的交互协议| jan|20200319|
|V1.3	|更新协议|	增加固件更新请求协议| jan|20200702|
|V1.4	|更新协议|	增加token协议字段| jan|20201015|




## 状态码说明


| status状态码 | 说明 |
| -------- | -------- |
| 200     | 操作成功     |
| 300     | 重复操作     |
| 400     | 用户或者密码错误     |
|401	  |客户端错误，请求包含语法错误或无法完成请求 |
|402	|非法操作，请先登录|
|403	|密码是默认的，需要修改|
|405	|已登出|
|406	|错误次数太多，密码被锁定|
|407	|输入密码和之前相同，请重新设定|
|408	|密码已修改|
|500	|服务器错误，服务器在处理请求的过程中发生了错误|
|600	|导入文件不存在|
|601	|文件MD5值不对|
|602	|文件类型不匹配|
|700    |The machine is in standby mode|
|800    |update success |
|801    | update fail|
|1000   |  agree update request|

## 相关参数说明
使能开关类： 0 代表关闭   1 代表打开


## login page
### `login in` 
```json
request: {"type":"login","username":"name","password":"passwd"}
```
```
response: {"type":"login","status":200,"ovrc":"2","token":"xxx"}
```
### `login out`
```json
request: {"type":"logout","token":"xxx"}
```
```
response: {"type":"logout","status":200}
```
### `change password`
```json
request: {"type":"password","username":"xxx","password":"xxx","token":"xxx"}
```
```
response: {"type":"password","status":200}
```

## input/output page
### `get page info` 
```json
request: {"type":"in_output_settings","direction":"get","section":"all","token":"xxx"}
```
```
response: {"type":"in_output_settings","status":200,"deviceName":"xxx","settingInfo":{
                "mastervolInfo":{
                            "input_select_item":["HDMI1","HDMI2","HDMI3","Aux","Optical","Bluetooth","ARC"],
                            "input_select":"0",       
                            "master_volume_range":["0","xx"],
                            "master_volume":"50",
                            "master_mute":"0"
                },
                "inputInfo":{
                            "input_enable":["1","1","1","1","1","1",1],
                            "input_name":["HDMI1","HDMI2","HDMI3","Aux","Optical","Bluetooth","ARC"],
                            "sound_mode_item":["2ch Stereo","5ch Stereo","Dilby PLll Movie"],
                            "sound_mode":["0","0","0","0","0","0","0"],
                            "max_volume_range":["0","100"],
                            "max_volume":["50","50","50","50","50","50","50"],
                            "input_gain_range":["-20","20"],
                            "input_gain":["0","0","0","0","0","0","0"]
                            },
                 "outputInfo":{
                             "speaker_size_item":["Large",..],
                             "speaker_size":["0","0","0","0","0","0"],
                             "crossover_item":["120"],
                             "crossover":["0","0","0","0","0","0"],
                             "slope_item"["12"],
                             "slope":["0","0","0","0","0","0"],
                             "out_level_range":["0","100"],
                             "out_level":["0","0","0","0","0","0"],
                             "distance_feet":["3.39","3.39","3.39","3.39","3.39","3.39"],
                             "distance_meters":["1.01","1.01","1.01","1.01","1.01","1.01"],
                             "test_signal":["0","0","0","0","0","0"]
                             }
                }
                            
}
```
<br>
### `set page info`
```
request: {"type":"in_output_settings","token":"xxx","direction":"put","section":"all","changed_item":
                       ["input_select","master_volume","master_mute","input_enable","input_name","sound_mode"，“max_volume",
                       "input_gain","speaker_size","crossover","slop","out_level","distance_feet","distance_meters","test_signal"]
                       "items":{
                               "input_select":"0",
                               "master_volume":{"index":"0","value":"50"},
                               "master_mute":{"index":"0","value":"1"},
                               "input_enable":{"index":"0","value":"1"},
                               "input_name":{"index":"0","value":"xxx"},
                               "sound_mode":{"index":"0","value":"1"},
                               "max_volume":{"index":"0","value":"51"},
                               "input_gain":{"index":"0","value":"20"},
                               "speaker_size":{"index":"0","value":"1"},
                               ....
                               }                               
}
```
```
response: {"type":"in_output_settings","status":200}
```

## configure page
### `get page info`
```json
request: {"type":"configure_settings","token":"xxx","direction":"get","section":"all"}
```
```
response: {"type":"configure_settings","status":200,"configures":{
                "system_settings":{
                                  "deviceName":"xxx",
                                  "modelName":"xxxx",
                                  "macAddress":"xxx",
                                  "firmwareVersion":"xxx",
                                  "serviceTag":"xxx",
                                  "bluetoothName":"xxx",
                                  "power_input_item":["HDMI1","HDMI2","HDMI3","Aux","Optical","Bluetooth"],
                                  "power_input":"0",
                                  "sound_mode_item":["2ch Stereo","5ch Stereo","Dilby PLll Movie"],
                                  "power_soud_mode":"0",
                                  "max_volume_range":["0","100"],
                                  "power_max_volume":"50"
                                  },
                   "cec_settings":{
                                  "cec_enable":"0",
                                  "power_on_enable": "0",
                                  "power_off_enable":"0",
                                  "source_enable":"0",
                                  "volume_enable":"0"
                                  },
               "general_settings":{
                                  "network_standby_enable":"0",
                                  "hdmi_audio_out_enable":"0"
                                  },
                    "ip_settings":{
                                  "dhcp_enable":"0",
                                  "ipAddress":"192.168.1.100",
                                  "gateway":"192.168.1.1",
                                  "subnetMask":"255.255.255.0",
                                  "dnsServer":"192.168.1.1"
                                  }
                    }
}
 ```
 
### `set page info`
```
request: {"type":"configure_settings","token":"xxx","direction":"put","section":"all","changed_item":
                       ["deviceName","power_input","sound_mode"，“max_volume","backup","restore","cec_enable","power_on_enable","power_off_enable","source_enable","volume_enable",
                       "network_standby_enable","hdmi_audio_out_enable","dhcp_enable","ipAddress","gateway","subnetMask","dnsServer"]
                       "items":{
                               "deviceName":"xxx",
                               "power_input":"0",
                               "power_sound_mode":"0",
                               "power_max_volume":"51",
                               "backup":{}
                               "restore":{"value":"name","md5":"xxx"},
                               ....
                               }                               
}
```
```
response: {"type":"configure_settings","url":"fileName","status":200}
```
## ovrc cloud page
### `get page info`
```json
request: {"type":"ovrc_cloud_settings","token":"xxx","direction":"get","section":"all"}
```
```
response: {"type":"ovrc_cloud_settings","status":200,"ovrcenable":"0","ovrcurl":"wss://cloud.ovrc.com",
                                        "ovrcport":"443","updatefreq":"60"}
```

### `set page info`
```json
request: {"type":"ovrc_cloud_settings","token":"xxx","direction":"put","section":"all","ovrcenable":"0","ovrcurl":"wss://cloud.ovrc.com",
                                        "ovrcport":"443","updatefreq":"60"}
```
```
response: {"type":"ovrc_cloud_settings","status":200}
```


## update
```json
request: {"type":"firmware_update_request","token":"xxx"}
```
```
response: {"type":"firmware_update_request","status":200}
```
```json
request: {"type":"firmware_update","firmware-name"："name","token":"xxx"}
```
```
response: {"type":"firmware_update","status":200}
```
## factory-reset
```json
request: {"type":"factory_reset","token":"xxx"}
```
```
response: {"type":"factory_reset","status":200}
```
      
## reboot
```json
request: {"type":"device_reboot","token":"xxx"}
```
```
response: {"type":"device_reboot","status":200}
```


                                    
