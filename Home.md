`data:text/html,<html><head><script>`
`function sleep(ms) {`
  `return new Promise(resolve => setTimeout(resolve, ms));`
`}`
`function newXKCDlink() {`
	`return 'https://m.xkcd.com/' + Math.floor((Math.random() * 2056) + 1) + '/'`
`}`
`async function carousel() {`
	`for(;;) {`
		`var res = await sleep(15000);`
		`if(Math.floor((Math.random() * 2) >= 1)) {`
					`document.getElementById('mainframe').src = 'https://app.powerbi.com/view?r=';`
		`}`
		`else`
		`{`
			`document.getElementById('mainframe').src = newXKCDlink();`
		`}`
	`}`
`}`
`</script></head><body onload="carousel();" style="overflow:hidden; margin: 0px; padding: 0px;"><iframe ID="mainframe" src="https://m.xkcd.com/" width=100% height=100% style="overflow:hidden; border:none" frameborder=0 ></iframe></body></html>`
