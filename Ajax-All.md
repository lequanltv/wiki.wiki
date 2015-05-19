jquery-ajax-form-submit

http://hayageek.com/jquery-ajax-form-submit/
***

jquery-ajax-load

	`$(".load_more").click(function (e) { //user clicks on button`
		`$(this).hide(); //hide load more button on click`
		`$('.animation_image').show(); //show loading image`
		`if(track_click <= total_pages) //make sure user clicks are still less than total pages`
		`{`
			`$.post('/site/load-more-course',{'page': track_click, 'q':key_search,'hl':language,'limit':limit}, function(data) {`
				`$(".load_more").show(); //bring back load more button`
				`$("#results").append(data); //append data received from server`
				`$("html, body").animate({scrollTop: $("#load_more_button").offset().top}, 500);`
				`$('.animation_image').hide(); //hide loading image once data is received`
				`track_click++; //user click increment on load button`
			`}).fail(function(xhr, ajaxOptions, thrownError) { `
				`alert(thrownError); //alert any HTTP error`
				`$(".load_more").show(); //bring back load more button`
				`$('.animation_image').hide(); //hide loading image once data is received`
			`});`
			
			`if(track_click >= total_pages)`
			`{`
				`$(".load_more").attr("disabled", "disabled");`
			`}`
		 `}`
		`});`