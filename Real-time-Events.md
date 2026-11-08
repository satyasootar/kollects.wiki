<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Real-time Events (Socket.io)</h1>
<h2>Client → server</h2>

Event | Payload | Notes
-- | -- | --
join-poll-room / leave-poll-room | { pollId } | Owner-only analytics room poll_<id>
join-form-room / leave-form-room | { formId } | Owner room form_<id>
join-quiz-room / leave-quiz-room | { formId } | Participant lobby for live quizzes

</body></html><!--EndFragment-->
</body>
</html>