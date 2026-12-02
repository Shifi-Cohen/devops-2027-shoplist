שיעור 9 — תשובות

1. ה-cluster רץ על המחשב שלי ואין לו כתובת באינטרנט, ולכן השרתים של GitHub לא יכולים להגיע אליו. וגם אם היה אפשר, היינו צריכות לשמור ב-GitHub מפתח ל-cluster.

2. ‏Sync בודק אם מה שרץ זהה למה שכתוב ב-Git, ו-Health בודק אם מה שרץ באמת עובד. למשל, אם ב-Git כתובה תגית של image שלא קיים, Argo CD יסנכרן (Synced), אבל ה-pods ייתקעו ב-ImagePullBackOff (Degraded).

3. ‏Argo CD לא מריץ helm install. הוא משתמש ב-Helm רק כדי לייצר YAML ומתקין אותו בעצמו, ולכן ל-Helm אין שום רישום של ההתקנה.

4. היו נשארים 4 pods, והאפליקציה הייתה מסומנת OutOfSync עד שמישהי הייתה לוחצת SYNC.

5. כי Git הוא מקור האמת: אם נחזור אחורה רק ב-cluster, ה-selfHeal יחזיר מיד את מה שכתוב ב-Git. ‏git revert משנה את Git עצמו ומשאיר תיעוד של מה שקרה.

6. ‏GitHub מונע את זה בכוונה: push שנעשה עם GITHUB_TOKEN לא מפעיל ריצה חדשה של ה-workflow.

7. כדי שהתגית תיכתב ב-Git רק אחרי שה-images כבר נמצאים ב-ghcr. בלי זה, Argo CD עלול לנסות למשוך image שעוד לא קיים, וה-pods ייתקעו ב-ImagePullBackOff.

8. אסתכל ב-Git: ה-commit האחרון של Deploy ב-values-registry.yaml מראה איזו תגית רצה. או שאפתח את האתר של Argo CD ואראה לאיזה commit האפליקציה Synced.