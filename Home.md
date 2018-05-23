https://help.ubuntu.com/community/SwapFaq

Welcome to the IOT wiki!
enable carema and SSL:
sudo apt-get install chromium-browser
sudo raspi-config

go to interface to select YES


ROS Master and websocket server:


sudo apt-get install ros-kinetic-rosbridge-suite

export ROS_MASTER_URI=http://192.168.1.16:11311
export ROS_HOSTNAME=192.168.1.16

roslaunch rosbridge_server rosbridge_websocket.launch


rostopic echo /alexa_command



sudo apt-get install ros-kinetic-camera-info-manager 

roslaunch  video_stream_opencv webcam.launch


rosrun image_view image_view image:=/webcam/image_raw _autosize:=true

rosrun image_view video_recorder image:="/webcam/image_raw" _filename:="/home/wma/video.avi"
$ls -l `which sh`
/bin/sh -> dash

$sudo dpkg-reconfigure dash #Select "no" when you're asked
[...]

$ls -l `which sh`
/bin/sh -> bash


Requst from Alex:

turn off light

{
	"version": "1.0",
	"session": {
		"new": true,
		"sessionId": "amzn1.echo-api.session.c78ae661-cbd6-424e-bbcf-2c66055a9253",
		"application": {
			"applicationId": "amzn1.ask.skill.9a732b67-5f4f-4898-8587-bc0686f85c53"
		},
		"user": {
			"userId": "amzn1.ask.account.AFMZE3TVVGAEFVCWO6RLFDCMC2YTPJ5SGVQQZY2RE6LCYZLTARZX2QAALIEXCHAMRDBFNOLXKHNC6CIIVV2PUPAYFTKE77M7OL3BPQAQ2DLAY5BOMS35456Z2XEYTAIKLSCJNZ6AKMXWLKJ5DCJ4DNZ5W43YMI63ZWNFYJCI2UBEKU2LXQAACXR7AOGLNKNTHE3DHFA42ZN6D3A"
		}
	},
	"context": {
		"AudioPlayer": {
			"playerActivity": "IDLE"
		},
		"Display": {},
		"System": {
			"application": {
				"applicationId": "amzn1.ask.skill.9a732b67-5f4f-4898-8587-bc0686f85c53"
			},
			"user": {
				"userId": "amzn1.ask.account.AFMZE3TVVGAEFVCWO6RLFDCMC2YTPJ5SGVQQZY2RE6LCYZLTARZX2QAALIEXCHAMRDBFNOLXKHNC6CIIVV2PUPAYFTKE77M7OL3BPQAQ2DLAY5BOMS35456Z2XEYTAIKLSCJNZ6AKMXWLKJ5DCJ4DNZ5W43YMI63ZWNFYJCI2UBEKU2LXQAACXR7AOGLNKNTHE3DHFA42ZN6D3A"
			},
			"device": {
				"deviceId": "amzn1.ask.device.AEDS2SSO4GTHNHR5X5TTT4SACOT46UNBKPNPTKEDSIXD6APU7H6JDWCCEUUVTF2VBECKUCYS2BQ6Y7XZI3RIE5WEGOYZNBBZ3CENIUE2IIV5F3C6NZXLVGMOR5WRPOGIATFWJFDSHXMZBXMI52UAG3QMEUYZMTEDBLXT3LVP7G2KLD6LOEYOU",
				"supportedInterfaces": {
					"AudioPlayer": {},
					"Display": {
						"templateVersion": "1.0",
						"markupVersion": "1.0"
					}
				}
			},
			"apiEndpoint": "https://api.amazonalexa.com",
			"apiAccessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJhdWQiOiJodHRwczovL2FwaS5hbWF6b25hbGV4YS5jb20iLCJpc3MiOiJBbGV4YVNraWxsS2l0Iiwic3ViIjoiYW16bjEuYXNrLnNraWxsLjlhNzMyYjY3LTVmNGYtNDg5OC04NTg3LWJjMDY4NmY4NWM1MyIsImV4cCI6MTUyNjQxNzg0OSwiaWF0IjoxNTI2NDE0MjQ5LCJuYmYiOjE1MjY0MTQyNDksInByaXZhdGVDbGFpbXMiOnsiY29uc2VudFRva2VuIjpudWxsLCJkZXZpY2VJZCI6ImFtem4xLmFzay5kZXZpY2UuQUVEUzJTU080R1RITkhSNVg1VFRUNFNBQ09UNDZVTkJLUE5QVEtFRFNJWEQ2QVBVN0g2SkRXQ0NFVVVWVEYyVkJFQ0tVQ1lTMkJRNlk3WFpJM1JJRTVXRUdPWVpOQkJaM0NFTklVRTJJSVY1RjNDNk5aWExWR01PUjVXUlBPR0lBVEZXSkZEU0hYTVpCWE1JNTJVQUczUU1FVVlaTVRFREJMWFQzTFZQN0cyS0xENkxPRVlPVSIsInVzZXJJZCI6ImFtem4xLmFzay5hY2NvdW50LkFGTVpFM1RWVkdBRUZWQ1dPNlJMRkRDTUMyWVRQSjVTR1ZRUVpZMlJFNkxDWVpMVEFSWlgyUUFBTElFWENIQU1SREJGTk9MWEtITkM2Q0lJVlYyUFVQQVlGVEtFNzdNN09MM0JQUUFRMkRMQVk1Qk9NUzM1NDU2WjJYRVlUQUlLTFNDSk5aNkFLTVhXTEtKNURDSjRETlo1VzQzWU1JNjNaV05GWUpDSTJVQkVLVTJMWFFBQUNYUjdBT0dMTktOVEhFM0RIRkE0MlpONkQzQSJ9fQ.Sw1b6Kut_bGTm8tuGLeID2t_ms4bCapofZPQjEI-e9OC2qgKE-4McE04ZMH7XZibFyhzq9fLZVulNtr2jaFJBg-uSR1_EEVFQwciNMHMfkBiCRD0l_hejbvEmA3kRnPvtAdw2BvXt9VBjnjLcU7J51KX_oqM1W9ykm31QYqYrUcR85dReArWQGgZuZlrdNgecQUDe4n-X2UMztQbLP1yjojwq7PJe3L7zEdyiW_AJVU4CVIl7kpZzmYO3F2FmAVvCsG1xfTIOawX-U0qJ5QsolIbtvN7zHmkE7YVKVq-kxPOPapHAaJGKBq8F4w4C1bwq00rSqD4NqU30Bc4WfY9FA"
		}
	},
	"request": {
		"type": "IntentRequest",
		"requestId": "amzn1.echo-api.request.5a93e7d8-8fa6-4949-acad-71e99344ab7e",
		"timestamp": "2018-05-15T19:57:29Z",
		"locale": "en-US",
		"intent": {
			"name": "turnofflight",
			"confirmationStatus": "NONE"
		}
	}
}

---------------
ask beep open room camara

{
	"version": "1.0",
	"session": {
		"new": true,
		"sessionId": "amzn1.echo-api.session.72f6a438-286d-44d6-870d-4e0a8a44cd0a",
		"application": {
			"applicationId": "amzn1.ask.skill.9a732b67-5f4f-4898-8587-bc0686f85c53"
		},
		"user": {
			"userId": "amzn1.ask.account.AFMZE3TVVGAEFVCWO6RLFDCMC2YTPJ5SGVQQZY2RE6LCYZLTARZX2QAALIEXCHAMRDBFNOLXKHNC6CIIVV2PUPAYFTKE77M7OL3BPQAQ2DLAY5BOMS35456Z2XEYTAIKLSCJNZ6AKMXWLKJ5DCJ4DNZ5W43YMI63ZWNFYJCI2UBEKU2LXQAACXR7AOGLNKNTHE3DHFA42ZN6D3A"
		}
	},
	"context": {
		"AudioPlayer": {
			"playerActivity": "IDLE"
		},
		"Display": {},
		"System": {
			"application": {
				"applicationId": "amzn1.ask.skill.9a732b67-5f4f-4898-8587-bc0686f85c53"
			},
			"user": {
				"userId": "amzn1.ask.account.AFMZE3TVVGAEFVCWO6RLFDCMC2YTPJ5SGVQQZY2RE6LCYZLTARZX2QAALIEXCHAMRDBFNOLXKHNC6CIIVV2PUPAYFTKE77M7OL3BPQAQ2DLAY5BOMS35456Z2XEYTAIKLSCJNZ6AKMXWLKJ5DCJ4DNZ5W43YMI63ZWNFYJCI2UBEKU2LXQAACXR7AOGLNKNTHE3DHFA42ZN6D3A"
			},
			"device": {
				"deviceId": "amzn1.ask.device.AEDS2SSO4GTHNHR5X5TTT4SACOT46UNBKPNPTKEDSIXD6APU7H6JDWCCEUUVTF2VBECKUCYS2BQ6Y7XZI3RIE5WEGOYZNBBZ3CENIUE2IIV5F3C6NZXLVGMOR5WRPOGIATFWJFDSHXMZBXMI52UAG3QMEUYZMTEDBLXT3LVP7G2KLD6LOEYOU",
				"supportedInterfaces": {
					"AudioPlayer": {},
					"Display": {
						"templateVersion": "1.0",
						"markupVersion": "1.0"
					}
				}
			},
			"apiEndpoint": "https://api.amazonalexa.com",
			"apiAccessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJhdWQiOiJodHRwczovL2FwaS5hbWF6b25hbGV4YS5jb20iLCJpc3MiOiJBbGV4YVNraWxsS2l0Iiwic3ViIjoiYW16bjEuYXNrLnNraWxsLjlhNzMyYjY3LTVmNGYtNDg5OC04NTg3LWJjMDY4NmY4NWM1MyIsImV4cCI6MTUyNjQxODAyMCwiaWF0IjoxNTI2NDE0NDIwLCJuYmYiOjE1MjY0MTQ0MjAsInByaXZhdGVDbGFpbXMiOnsiY29uc2VudFRva2VuIjpudWxsLCJkZXZpY2VJZCI6ImFtem4xLmFzay5kZXZpY2UuQUVEUzJTU080R1RITkhSNVg1VFRUNFNBQ09UNDZVTkJLUE5QVEtFRFNJWEQ2QVBVN0g2SkRXQ0NFVVVWVEYyVkJFQ0tVQ1lTMkJRNlk3WFpJM1JJRTVXRUdPWVpOQkJaM0NFTklVRTJJSVY1RjNDNk5aWExWR01PUjVXUlBPR0lBVEZXSkZEU0hYTVpCWE1JNTJVQUczUU1FVVlaTVRFREJMWFQzTFZQN0cyS0xENkxPRVlPVSIsInVzZXJJZCI6ImFtem4xLmFzay5hY2NvdW50LkFGTVpFM1RWVkdBRUZWQ1dPNlJMRkRDTUMyWVRQSjVTR1ZRUVpZMlJFNkxDWVpMVEFSWlgyUUFBTElFWENIQU1SREJGTk9MWEtITkM2Q0lJVlYyUFVQQVlGVEtFNzdNN09MM0JQUUFRMkRMQVk1Qk9NUzM1NDU2WjJYRVlUQUlLTFNDSk5aNkFLTVhXTEtKNURDSjRETlo1VzQzWU1JNjNaV05GWUpDSTJVQkVLVTJMWFFBQUNYUjdBT0dMTktOVEhFM0RIRkE0MlpONkQzQSJ9fQ.VUO_p_9ewBh59ed58yW7cLjpE38U3Owns_B3STKJT7vkMmd62-koVDFZzH4gLLxAWC5TeuuZOo4L2uY50U1hUOoa9KFG0dumKGlAGNfSzFUoKuT67W8wCqP60YEVrmIfwAGNWF0-oceQyLC2iO-_5M8Ltk2sHApm9xp-FC2y2cK8ob4Xeyjb1Gm_62K5xgiDCL0TeT_2YRsFLuJsB6tXAXkoaA2L_ix_b6PehroYnVgtKyo29qMWPmUPpLSW6xDB155UGUddSwllYU0OSC30yr9GAw0-PwMEblvbb0AvifzmPMPms623p9uc0hphe51LZ-9p3jmwMh1S9zt1EXDMLQ"
		}
	},
	"request": {
		"type": "IntentRequest",
		"requestId": "amzn1.echo-api.request.bdcf6c02-b40a-41d5-92ff-a8090ae9f9ac",
		"timestamp": "2018-05-15T20:00:20Z",
		"locale": "en-US",
		"intent": {
			"name": "opencamara",
			"confirmationStatus": "NONE",
			"slots": {
				"place": {
					"name": "place",
					"value": "room",
					"resolutions": {
						"resolutionsPerAuthority": [
							{
								"authority": "amzn1.er-authority.echo-sdk.amzn1.ask.skill.9a732b67-5f4f-4898-8587-bc0686f85c53.homeplace",
								"status": {
									"code": "ER_SUCCESS_MATCH"
								},
								"values": [
									{
										"value": {
											"name": "room",
											"id": "fef2576d54dbde017a3a8e4df699ef6d"
										}
									}
								]
							}
						]
					},
					"confirmationStatus": "NONE"
				}
			}
		}
	}
}




